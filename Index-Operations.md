# Single Node - Multi-Threaded
## Helpers
### SearchLayer
* checks all of the vectors in the upper layer cluster and fills the lower layer with the closest vectors
* Parameters:
  + Query Vector[in]: q
  + Number of Candidates[in]: n
  + Upper Layer[in]: ul -> list like structure
  + Lower Layer[in/out]: ll -> priority queue like structure
* Returns:
  + a list of upper layer nodes that need to be reread
* Requires:
  + All clusters in the ul should be on the same level/layer
  + ll.size cannot be larger than n
  + if initial size of ll is not 0, all clusters in ll should be in the level exactly below the clusters in the ul.
```
foreach clusterId, version in ul:
    c <- read&pin(clusterId, version)
    start = Read(visibleSize)
    end = 0 
    if (version is outdated or is deleted): // todo check and if it fails to many times remove it
        if(cachedDist != null): return [c] -> to signall the caller to reread the whole layer
        remove(c)
        add(c) to need reread
        continue
    while start != end:
        // todo: during reread we may see new version of another v ector that we read and was valid so we also need to handle that!
        foreach vector in c[end->start]:(use visible size instead of reserved size for reads and read from the last vector)
            if vector state is outdated && vector is not read in the cluster already: needReread = True, needReread.insert(vector - for assertion purposes), continue;
            elif vector is not visible: continue // if outdated and read in the clsuter this condition will cause us to continue
            check if vectorId is already inserted into the list before the call to this function and if it has a cached dist and different location
            return [c] to signal need to reread the layer and otherwise ignore and continue
            if already seen this vectorId in the same cluster -> assert it is migrating and ignore
            ll.push(dist(vector.data, q) or use cached dist if applicable, vector.id, vector.offset, c.id)
            if ll.size > n: ll.popFarthest()
         if needReread:
             end = start
             start = Read(visibleSize)
         else:
             start = end
    
    unpin(c)
```

### ANNSearchDetail
* Starts an ANN search from the root of the tree and goes down to the last level returning the ANN of the query vector in that level.
* Parameters:
  + Query Vector[in]: q
  + Number of requested neighbors[in]: k
  + Internal Node Search Span[in]: ins 
  + Leaf Node Search Span[in]: lns
  + start level[in]: startLevel
  + last level[in]: lastLevel
  + sorted type[in]: st -> {none, most_similar, least_similar}
  + Layers[in/out]: layers -> a list containing tree height number of lists
* Returns:
  + N/A
* Requires:
  + startLevel should be lower than or equal to root level
  + lastLevel should be lower than startLevel
  + layers[lastLevel:rootId.level] cannot be empty lists
```
currentLevel = startLevel
while (currentLevel > lastLevel):
   switch (currentLevel - 1):
       case lastLevel: span = k; break
       case InternalNode: span = ins; break
       case LeafNode: span = lns; break
       case else: error
    needReread = SearchLayer(q, n=span, ul=layers[currentLevel], ll=layers[currentLevel - 1])
    if (layers[currentLevel - 1].size == 0):
       if (currentLevel != rootLevel): layers[currentLevel] = []; currentLevel++
       continue
    else if (needReread.notEmpty):
       needReread = SearchLayer(q, n=span, needReread, ll=layers[currentLevel - 1], cachedDistances)
       if (needReread.notEmpty)
           if (currentLevel != rootLevel): layers[currentLevel] = []; currentLevel++
           continue
    currentLevel--
    sort(layers[currentLevel], st)
```

### ChangeVectorState
* Updates a vectors state
* Parameters:
  + Vector ID[in]: id
  + Location[in]: loc -> vector location in container
  + clusterEntry[in]: container -> locked in shared mode
  + target Vector State[in]: expState -> [Valid, Migrated]
  + target Vector State[in]: targetState -> [Valid, Invalid, Migrated]
* Returns:
  + Status
* Requires:
  + If expState ==Migrated <=> targetState == Valid
  + if id.level is vertex/cluster and targetState is Invalid then the cluster should be locked in exclusive mode
  + if id.level is vertex/cluster and targetState is Migrated then the cluster should be locked in shared mode
```
assert(loc.containerId == clusterEntry.id)
assert(clusterEntry[loc.offset].id == id)
assert(expState == Migrated <=> targetState == Valid)
if (expState ==Migrated)
    clusterEntry[loc.offset].state.atomicStore(valid)
    return succ

// we currently do not have inplace update for vectors therefore:
// if the target vector is a vector, it is either deleted, or being moved to "another" cluster.(it cannot be in middle of insertion as the user
// will not have the ID of the vector until after the insertion). As a result if oldState is Invalid that means that either the vector is already
// deleted or it is moved to another cluster and if the oldState is Moving it means that the vector is being moved to another cluster.
// if the target vector is a cluster, then we can be sure that it is locked exclusively, as vertex deletion is considered a major update by
// definition. Therefore, it cannot be inplace-updated(as this is also a major update result), nor can it be in middle of migration. Moreover, if
// the oldstate is Invalid it means that the vertex was either deleted(not possible because we are deleting it right now!) or was migrated.
// However, it is also impossible for the vertex to be migrated at this point because we have read the vertex location after getting the
// exclusive lock on the cluster which means that at this point the location is the latest location! Therefore, if this is a vertex, we should be
// able to use atomicStore instead of CAS.
if id.level == vertex:
    if (targetState == Invalid):
        // deletion
        assert(id is locked in exclusive mode)
        assert(clusterEntry[loc.offset].state == valid)
        clusterEntry[loc.offset].state.atomicStore(Invalid)
        return Succ
    else:
        assert(id is locked in shared mode)
        assert(clusterEntry[loc.offset].state != Invalid)

return CAS clusterEntry[loc.offset].state: Valid -> targetState
```

## Core
### InsertInto
* Inserts a vector into a cluster
* Parameters:
  + Vector[in]: vector -> vector data & vector Id pairs
  + clusterEntry[in]: container  -> locked in shared mode
  + markedForInplaceUpdate[optinal input]: markedId, markedOffset
  + bool[in] releaseCluster
* Returns:
  + Status
```
// Note: we do not need a seperate outdated state as if a Migrating state has happened due to migration, it will either be completed or changed back to valid before it unlocks the page and as a result no major updates can remove in-progress migrations.
clusterEntry.cluster.state[markedOffset].AtomicStore(Migrated) // this is to ensure that an MVCC read does not completely miss this cluster if it is read in a bad window of time. Since we still have a reference to it, we do not need to Unpin the version for marked id here.

assert(clusterEntry.state != Deleted)
while (true):
    oldSize = FAA(clusterEntry.size, vectors.size) -> reserve some space
    if (oldSize+vectors.size > clusterMaxSize):
        FAS(clusterEntry.size, vectors.size)
        // cluster is full and we need to either compact or split
        succ = CAS clusterEntry.state: Stable -> Full -> split/compaction in progress
        if (succ):
            UpgradeAccessToExclusive(clusterEntry)
            if ((clusterEntry.size + vectors.size - clusterEntry.numDeleted) * someFactor(1.02-1.1?) <= clusterMaxSize):
                compact&insert(clusterEntry, vectors, statusList)
            else if (clusterEntry.size + vectors.size - clusterEntry.numDeleted) > clusterMaxSize:
                split&insert(clusterEntry, vectors, statusList)
            else:
                DowngradeToShared(clusterEntry)
                clusterEntry.state = Stable
                SignallAll(clusterEntry)
                continue

            if releaseCluster:
               clusterEntry.state = Stable
               Unlock&SignalAll(clusterEntry)
            else:
               DowngradeToShared(clusterEntry)
               clusterEntry.state = Stable
               SignallAll(clusterEntry)
            return Success
        else:
            WaitForMajorUpdate(clusterEntry)
            if (oldState == Full or oldState == Deleted(can it happen?)):
                if (oldState == Full): clusterEntry.cluster.state[markedOffset].AtomicStore(Valid)
                if releaseCluster: Unlock(clusterEntry)
                return Failed
            else if (oldState == DIP(can it happen?)):
                assert false?
            else: assert false?    
    copy(vectors.data, clusterEntry.cluster.vectorAddr(oldSize))
    foreach v in vectors:
        clusterEntry.cluster.id[v.offset?] = v.id
        if (v is vertex):
            buffer.pinVersion(v.id, v.version) // at this point since we are shared locked and migration can't happen, we can pin the version here -> assert v.version is the newest version!
            clusterEntry.cluster.version[v.offset?] = v.version
        clusterEntry.cluster.state[v.offset?].AtomicStore(Valid)
    clusterEntry.visibleSize.FAA(vectors.size)
    foreach v in vectors:
        Buffer.UpdateVectorLocation(v.id, oldSize, clusterEntry.version, clusterEntry.id, UnpinOld=True, PinNew=True)
        oldSize++
    clusterEntry.cluster.state[markedOffset].AtomicStore(OutDated)
    UnpinVersion(markedId, clusterEntry.cluster.version[markedOffset])
    if releaseCluster: Unlock(clusterEntry)
    return Succ
```

### PruneAtRootAndRelease
* deletes the current root
* Parameters:
  + clusterEntry[in]: rootCluster -> locked in exclusive mode
* Returns:
  + N/A
```
if (container.size - container.numDeleted == 0): // then the index should be empty and we can reset the whole index? release and return
if (container.size - container.numDeleted > 1): // then we do not need to prune and release and return
assert(container.size - container.numDeleted == 1)
newRootId = rootCluster.childId
Buffer.UpdateVectorAddress(newRootId, INVALID?, PinNew=False? UnpinOld=True?)
rootId.atomicStore(newRootId)
rootCluster.UnpinVersion() ??? // because rootId was referencing it and now it is not?
release rootCluster and signall

newRoot = read(newRootId, shared)
if newRoot is not deleted and newRootId == atomicRead(rootId):
    PruneIfNeededAndRelease(newRoot)
else: Unlock(newRoot)
```

### PruneEmptyVertexAndRelease
* deletes the target vertex
* Parameters:
  + clusterEntry[in]: cluster -> locked in exclusive mode
* Returns:
  + N/A
```
if (container.size - container.numDeleted >= 1): nothing to do -> return
assert(container.size - container.numDeleted == 0)
loc = buffer.GetVectorLocation(cluster.id)
while (true):
    parent = read(loc.containerId, Shared)
    currLoc = buffer.GetVectorLocation(cluster.id)
    if loc == currLoc: break
    loc = currLoc
    unlock(parent)
if (parent is deleted): 
    assert(self == rootId)
    PruneAtRootAndRelease(container)
    return
assert(we are not root!)
DeleteVectorAndReleaseParent(container.id, parentEntry, loc) // should not fail as we are deleting a vertex!
// handle release and signal and state and return
```

### PruneIfNeededAndRelease
* deletes a vector from a cluster
* Parameters:
  + clusterEntry[in]: cluster -> locked in shared mode
* Returns:
  + N/A
```
    atomicRead(rootId)
    if (rootId.level == Leaf): // nothing to do here -> release and return -> assert self==root
    if (container.id == rootId):
        assert(rootId.level != leaf and we can be sure that we will remain root as changing root requires X lock on the current root and we have a
               shared lock on it)
        if (container.size - container.numDeleted > 1): // no need to prune -> release the lock and return
        succ = CAS container.state: Stable -> DIP -> delete in progress
        if (succ):
            UpgradeAccessToExclusive(container)
            assert(container.id == rootId && rootId.level != Leaf)
            PruneAtRootAndRelease(container)
            return
        else:
            if (state == DIP || Deleted) //someone else is/has handled it -> unlock and return
            else if (state == Full) // waitforUnlock then goto start of function ???
            else // assert false ???
    if (container.size - container.numDeleted >= 1): Unlock and return
    succ = CAS container.state: Stable -> DIP -> delete in progress
    if (succ):
        UpgradeAccessToExclusive(container)
        if (container.size - container.numDeleted >= 1): // no need to prune -> release the lock if needed and return
        atomicRead(rootId)
        if (rootId.level == Leaf): // nothing to do here -> release and signal ... and return -> assert self==root
        if (container.id == rootId):
            PruneAtRootAndRelease(container)
        else:
            PruneEmptyVertexAndRelease(container)
        return
    else:
        if (state == DIP || Deleted) //someone else is/has handled it -> unlock and return
        else if (state == Full) // waitforUnlock then goto start of function ???
        else // assert false ???
```

### DeleteVectorAndReleaseParent
* deletes a vector from a cluster
* Parameters:
  + Vector ID[in]: id
  + clusterEntry[in]: container  -> locked in shared mode
  + Location[in]: loc -> vector location in container
* Returns:
  + Status
```
state = failed
assert(loc.containerId == containerId)
assert(container[loc.offset].id == id)
state = ChangeVectorState(id, loc, container, Valid -> Invalid)
if (id.level == vertex): assert(state == succ)

if state == succ:
    Buffer.UpdateVectorLocation(id, INVALID_OFFSET, INVALID_Version, INVALID_CLUSTERID, PinNew=N/A, UnpinOld=True)
    Buffer.UnpinVersion(id, container[loc.offset].version)
    oldNumDeleted = container.FAS(numDeleted, 1)
    assert oldNumDeleted > 0
    
    PruneIfNeededAndRelease(container)
    return Succ
else:
   Unlock(container)
   return failed
```

### Compact&Insert
* Inserts a vector into a cluster
* Parameters:
  + Vector[in]: vectors -> vector data & vector Id pairs
  + clusterEntry[in]: container  -> locked in exclusive mode
* Returns:
  + N/A
```
newCluster = AllocateMemory&Init() // do not increment the version!
foreach v in container:
    if v.isValid:
        newCluster.simpleInsert(v)
assert(newCluster.size > 0)
foreach v in vectors:
    newCluster.simpleInsert(v)
    pinVersion(v.id, v.version)

container.UpdateClusterPtr(container, newCluster) // we need to keep the version pin but reset the readerpin and also change the reader pin for the old cluster so that it is deleted when the last reader is done with it.
// the last reader which deleted the old cluster should also unpin all migrating vectors
foreach v in newCluster:
    Buffer.UpdateVectorLocation(v.id, v.offset(the only affected thing), new version, container.id, PinNew=True, UnpinOld=True)
```

### Split&Insert
* Inserts a vector into a cluster
* Parameters:
  + Vector[in]: vectors -> vector data & vector Id pairs
  + clusterEntry[in]: target -> locked in exclusive mode
* Returns:
  + N/A
```
newClusters = ClusteringAlgorithm(target, vectors) -> creates new clusterEntrys and locks them in exclusive mode and simpleinserts vectors in them without(!!) updating their(children) meta data location -> moreover it ignores migrating vectors -> it also pins all children if they are vertices
// todo optimization: if we can gurantee that no migration will happen for newly created clusters, then we can lock them in shared mode instead and allow updates to them to go through as long as they do not cause a major update
if (target == root):
    ExpandTree(newClusters)
    return

// todo: a better solution is to use logs to find out if the parent is spitted and if so check which sibling should we insert the vectors to
targetLoc = Buffer.GetLocation(target.id)

while(true):
    while(true):
        parent = Read(targetLoc.containerId, Shared)
        currLoc = Buffer.GetLocation(target.id)
        if currLoc == targetLoc: break
        targetLoc = currLoc
        Unlock(Parent)
    if parent is deleted:
        assert(target == root)
        ExpandTree(newClusters)
        return
    if (!InsertInto(newClusters, parent, release=false, markedId=target.id, markedOffset=targetLoc.offset))
        Unlock(parent)
        continue
updateClusterPtr(target) -> we should not unpin oldversion here
Unlock(parent) 
foreach cluster in newClusters:
     if cluster != target: Unlock(cluster)
```

### ExpandTree
* Inserts a vector into a cluster
* Parameters:
  + Vector[in]: vectors -> vector data & vector Id pairs
* Returns:
  + N/A
```
newRoot = AlocateClusterForRootAndInit()
lock(newRoot, S)
pinVersion(newRootId, version=0)
atomicStore(rootId, newRootId)
InsertInto(newRoot, vectors, release=True) // should not fail
return
```

## BGTasks
### Migration
* Migrates a vector from a src to a dest cluster
* Parameters:
  + Vector ID[in]: id
  + ContainerVersion[in]: oldContainerExpVersion
  + ContainerVersion[in]: newContainerExpVersion
  + Vector ID[in]: oldContainerId
  + Vector ID[in]: newContainerId
* Returns:
  + Status
```
if (id.level == vertex)
    succ = TryLockCluster(id, Shared) -> locks the page in shared mode
    if (!succ)
       return failed

// todo use logs to handle the case where versions do not match
if (oldContainerId < newContainerId):
    oldContainerEntry = ReadBufferEntry(oldContainerId, Shared, blocking=true) -> locks the page in shared mode
    loc = Buffer.GetLocation(id)
    if loc.containerId != oldContainerId or oldContainerExpVersion != loc.containerVersion:
        // the vector is deleted or migrated or the container was updated(the centroid has changed)
        Unlock(oldContainerEntry)
        UnlockIfNeeded(id)
        return Failed
    assert(loc.containerVersion == oldContainerEntry.version)
    newContainerEntry = ReadBufferEntry(newContainerId, Shared, blocking=true) -> locks the page in shared mode
    if newContainerExpVersion != newContainerEntry.version:
        // the vector is deleted or migrated or the container was updated(the centroid has changed)
        Unlock(newContainerEntry)
        Unlock(oldContainerEntry)
        UnlockIfNeeded(id)
        return Failed
else:
    same thing in the reverse order(first lock the newContainer)

assert(oldContainerEntry[loc.offset].id == id)
succ = ChangeVectorState(id, loc, oldContainerEntry, Valid -> Migrated)
if !succ:
     Unlock(oldContainerEntry, newContainerEntry) // I have to unlock in the reverse order that they were locked -> todo: need if check
     UnlockIfNeeded(id)
     return Failed

succ = InsertInto([oldCluster[id], id], newContainerEntry, releaseCluster=True)
if (!succ):
    ChangeVectorState(id, loc, oldContainerEntry, Migrated -> Valid)
Unlock(oldContainerEntry)
UnlockIfNeeded(id)

return succ
```

### BGCompaction
* compacts a vertex
* parameters:
  + VectorID id
* Returns:
  + N/A
```
lock the vertex in exclusive mode
check if there are any deleted vectors(reserved - numDeleted)
if not: check if there are any migrating vectors (can we also add numDeleted for these ones?)
check if vertex size becomes 0 if all vertices are deleted -> if so, delete any migrating ones and call prune
else simply call compaction
release
```

### Merge
* deletes a vertex and inserts it's vectors into the closest sibling to the vertex
* Parameters:
  + ContainerVersion[in]: oldContainerExpVersion
  + ContainerVersion[in]: newContainerExpVersion
  + Vector ID[in]: oldContainerId
  + Vector ID[in]: newContainerId
* Returns:
  + N/A
```
// todo use logs to handle the case where versions do not match
Lock both clusters in order of id -> the smaller cluster will be locked in X mode and the larger one in the shared mode
Check versions match
Mark every vector in small cluster as Moving
Insert them all into the other cluster(if failed unlock and abort -> version has changed)
Unlock target cluster
delete all vectors from the old cluster which should execute prune
```

## API
### Insert
* Inserts a new vector to the index
* Parameters:
  + VectorData[in]: v
  + Search Span[in]: span
* Returns:
  + VectorID
```
layers=[[]... [rootId]]
VectorID id = getNewID()
startLevel=root
ANNSearchDetail(query=v, k = 1, ins = span, lns = 1, startLevel=startLevel, lastLevel=Leaf, sorted=none, layers)
startLevel = LeafLevel 
while (true):
    LeafContainer = Read(layers[LeafLevel][0](only element).id, Shared)
    if (layers[LeafLevel][0](only element).version == LeafContainer.version &&
        InsertInto([v, id, version=0], LeafContainer, release=True)):
        return
    if (LeafContainer.isLocked): Unlock(LeafContainer)
    layers[LeafLevel].empty
    startLevel = LeafLevel - 1
    ANNSearchDetail(query=v, k = 1, ins = span, lns = 1, startLevel=startLevel, lastLevel=Leaf, sorted=none, layers)

return id
```

### Delete
* Deletes a vector from the index
* Parameters:
  + VectorID[in]: id
* Returns:
  + status
```
assert(id.level == vector)
do:
    loc = Buffer.GetLoc(id)
    if (loc.isDeleted):
        return fail(already deleted/does not exist)
    parent = Read(loc.containerId, Shared)
while(DeleteVectorAndReleaseParent(id, parent, loc=loc))
return Succ
```

### ANNSearch
* Parameters:
  + VectorData[in]: query
  + Number of requested neighbors[in]: k
  + Internal Node Search Span[in]: ins 
  + Leaf Node Search Span[in]: lns
  + sorted type[in]: st -> {none, most_similar, least_similar}
* Returns:
  + a List of VectorIDs and their distance
```
layers=[[]... [rootId]]
ANNSearchDetail(query=query, k = k, ins = ins, lns = lns, startLevel=root, lastLevel=vector, sorted=sorted , layers)
return layers.back()
```
# Single MN - Multiple CNs
