# Single Node - Multi-Threaded
## Helpers:
### SearchLayer:
* checks all of the vectors in the upper layer cluster and fills the lower layer with the closest vectors
* Parameters:
  + Query Vector[in]: q
  + Number of Candidates[in]: n
  + Upper Layer[in]: ul -> list like structure
  + Lower Layer[in/out]: ll -> priority queue like structure
* Returns:
  + N/A
* Requires:
  + All clusters in the ul should be on the same level/layer
  + ll.size cannot be larger than n
  + if initial size of ll is not 0, all clusters in ll should be in the level exactly below the clusters in the ul.
```
foreach clusterId in ul:
    c <- read&pin(clusterId)
    foreach vector in c:
        if vector is not visible: continue
        ll.push(dist(vector.data, q), vector.id)
        if ll.size > n: ll.popFarthest()
    unpin(c)
```

### ANNSearchDetail:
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
  + layers[startLevel:lastLevel] should be empty lists
```
currentLevel = startLevel
while (currentLevel > lastLevel):
   switch (currentLevel - 1):
       case lastLevel: span = k; break
       case InternalNode: span = ins; break
       case LeafNode: span = lns; break
       case else: error
    SearchLayer(q, n=span, ul=layers[currentLevel], ll=layers[currentLevel - 1])
    if (layers[currentLevel - 1].size == 0):
       if (currentLevel != rootLevel): layers[currentLevel] = []; currentLevel++
       continue
    currentLevel--
    sort(layers[currentLevel], st)
```
## Core:
### InsertInto:
* Inserts a batch of vectors into a cluster
* Parameters:
  + Vectors[in]: vectors -> a list of vector data & vector Id pairs
  + Vector ID[in]: containerId
  + Version[optional in]: expectedContainerVersion
* Returns:
  + Status
* Requires:
  + foreach vectorPair in vectors vectorPair.id.level == containerId.level - 1
```
clusterEntry, blocked = ReadBufferEntry(containerId, Shared, blocking=true) -> locks the page in shared mode
if blocked or (expectedContainerVersion != null && expectedContainerVersion != clusterEntry.version):
    // The page has been modified by a major update
    Unlock(clusterEntry)
    return Failed
oldSize = FAA(clusterEntry.size, vectors.size) -> reserve some space
if (oldSize+vectors.size > clusterMaxSize):
    // cluster is full and we need to either compact or split
    succ = CAS clusterEntry.state: ??? -> UIP -> update in progress
    if (succ):
        UpgradeAccessToExclusive(clusterEntry)
        if ((clusterEntry.size - clusterEntry.numDeleted) * someFactor(?) <= clusterMaxSize):
            compact&insert(clusterEntry, vectors, statusList)
        else:
            split&insert(clusterEntry, vectors, statusList)
        clusterEntry.state = ???
        Unlock&Signal(clusterEntry)
        return Success
    else:
        WaitForMajorUpdate(clusterEntry)
        Unlock(clusterEntry)
        return Failed

copy(vectors.data, clusterEntry.cluster.vectorAddr(oldSize))
foreach v in vectors:
    clusterEntry.cluster.id[oldSize] = v.id
    clusterEntry.cluster.MSN[oldSize] = v.MSN -> Migration Sequence Number -> should be 0 for newly created vectors
    clusterEntry.cluster.state[oldSize].AtomicStore(Valid)
    Buffer.UpdateVectorLocation(v.id, oldSize, clusterEntry.version, clusterEntry.id)
    oldSize++
Unlock(clusterEntry)
return Succ
```

### DeleteFrom:
* Deletes a vector from a cluster
* Parameters:
  + Vector ID[in]: id
  + Vector ID[in]: containerId
  + Expected Vector State[in]: expState -> [Valid, Moving]
* Returns:
  + Status
* Requires:
  + if id.level is vertex/cluster then the cluster should be locked in exclusive mode or expState should be Moving and the cluster should be locked in
    shared mode
```
clusterEntry = ReadBufferEntry(containerId, Shared, blocking=true) -> locks the page in shared mode
loc = Buffer.GetLocation(id)
if loc.containerId != containerId:
    assert(id.level == vector)
    // the vector is deleted or migrated
    Unlock(clusterEntry)
    return Failed

if (expState == Moving)
    assert(clusterEntry[loc.offset].id == id)
    assert(clusterEntry[loc.offset].state == moving)
    clusterEntry[loc.offset].state.atomicStore(Invalid)
    // updating location in buffer is handled by the caller
    oldNumDeleted = clusterEntry.FAS(numDeleted, 1)
    assert oldNumDeleted > 0
    if (clusterEntry.size - oldNumDeleted - 1 < clusterMinSize):
         succ = CAS clusterEntry.state: ??? -> UIP -> update in progress
         if (succ):
            UpgradeAccessToExclusive(clusterEntry)
            if (clusterEntry.size - oldNumDeleted - 1 < clusterMinSize):
                Merge(clusterEntry)
            clusterEntry.state = ???
    Unlock(clusterEntry)
    return Succ

assert(expState == Valid)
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
    assert(clusterEntry[loc.offset].id == id)
    assert(clusterEntry[loc.offset].state == valid)
    clusterEntry[loc.offset].state.atomicStore(Invalid)
    Buffer.UpdateVectorLocation(id, INVALID_OFFSET, INVALID_Version, INVALID_CLUSTERID)
    oldNumDeleted = clusterEntry.FAS(numDeleted, 1)
    assert oldNumDeleted > 0
    if (clusterEntry.size - oldNumDeleted - 1 < clusterMinSize):
         succ = CAS clusterEntry.state: ??? -> UIP -> update in progress
         if (succ):
            UpgradeAccessToExclusive(clusterEntry)
            if (clusterEntry.size - oldNumDeleted - 1 < clusterMinSize):
                Merge(clusterEntry)
            clusterEntry.state = ???
    Unlock(clusterEntry)
    return Succ

while (true):
    if loc.containerId != containerId:
        // The cluster has been either deleted or moved
        Unlock(clusterEntry)
        return Failed
    assert(clusterEntry[loc.offset].id == id) -> even for inplace update we just set the vector to invalid
    
    succ = CAS clusterEntry[loc.offset].state: expState/Valid -> Invalid
    if succ:
         Buffer.UpdateVectorLocation(id, INVALID_OFFSET, INVALID_Version, INVALID_CLUSTERID)
         oldNumDeleted = clusterEntry.FAS(numDeleted, 1)
         assert oldNumDeleted > 0
         if (clusterEntry.size - oldNumDeleted - 1 < clusterMinSize):
             succ = CAS clusterEntry.state: ??? -> UIP -> update in progress
             if (succ):
                UpgradeAccessToExclusive(clusterEntry)
                if (clusterEntry.size - oldNumDeleted - 1 < clusterMinSize):
                    Merge(clusterEntry)
                clusterEntry.state = ???
        Unlock(clusterEntry)
        return Succ
    else:
         Unlock(clusterEntry)
         return Failed
```

### Migration:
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
if (id.level > vector)
    succ = TryLockCluster(id, Shared) -> locks the page in shared mode
    if (!succ)
       return failed

oldContainerEntry = ReadBufferEntry(oldContainerId, Shared, blocking=true) -> locks the page in shared mode
loc = Buffer.GetLocation(id)
if loc.containerId != containerId or oldContainerExpVersion!= loc.containerVersion:
    // the vector is deleted or migrated or the container was updated(the centroid has changed)
    Unlock(oldContainerEntry)
    UnlockIfNeeded(id)
    return Failed

assert(oldContainerEntry[loc.offset].id == id)
succ = CAS oldContainerEntry[loc.offset].state: Valid -> Moving
oldCluster = Pin(oldContainerId)
Unlock(oldContainerEntry)
if !succ:
     UnlockIfNeeded(id)
     Unpin(oldContainerId)
     return Failed

succ= InsertInto([oldCluster[id], id], newContainerId, newContainerExpVersion)
Unpin(oldContainerId)
if !succ:
     // todo problem: what if the oldContainer has a major update at this time and the location is changed? this can also affect the location of the
     // vector and overwrite it unless we do not update it at insert in this case!
     oldContainerEntry = ReadBufferEntry(oldContainerId, Shared, blocking=true)
     loc = Buffer.GetLocation(id)
     assert(loc.containerId == oldContainerId)
     assert(oldContainerEntry[loc.offset].id == id)
     assert(oldContainerEntry[loc.offset].state == moving)
     oldContainerEntry[loc.offset].state.atomicStore(Valid)
     Unlock(oldContainerEntry)
     UnlockIfNeeded(id)
     return Failed
???????
```
## API:


# Single MN - Multiple CNs
