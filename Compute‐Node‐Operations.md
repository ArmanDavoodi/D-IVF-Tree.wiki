### SearchLayer
* An ANN search on clusters on a list of clusters in the same level.
* Parameters:
  + VectorData[in]: query
  + uint8[in]: span
  + SortedList<{VectorID, Version, Dist}>[in]: upper_layer
  + SortedList<{VectorID, Version, Dist}>[out]: lower_layer
```
atomic<bool> ready[upper_layer.size()] = {false...}
atomic<uint8> num_ready = 0
atomic<bool> seen[upper_layer.size()] = {false...}
uint8 num_seen = 0
Vector<Tasks> tasks
Vector<Tasks> final_tasks
bufferMgr->prefetch(upper_layer{.id, .version}, ready, &num_ready) -> should read uncached clusters from remote and locally pins their memory to make sure they are not collected
while (num_seen < upper_layer.size):
   while (num_ready.load(acquire) > 0):
       for i = [0, upper_layer.size):
           if seen[i] || !ready[i]: continue
           seen[i] = true
           num_seen++
           num_ready.FAS(1) -> assert that return value(old) is not 0!
           tasks.push(new Task(upper_layer[i]))
       SearchTasks->BatchPush(tasks.last, tasks.back)
   for t in tasks:
       if t.done || !t.get.CAS: final_tasks.push(t); continue;
       Search(t)
       t.done = true
   tasks.clear()
   // todo: should we help others by becoming a bg_searcher until all our tasks are handled?
// same as single node: wait for all tasks to be done
UnpinAllClusters of the layer as they were prefetched. -> we should no longer pin/unpin in the searchVertex
```

### SearchRoot
* Will be same as single node because we need to have read and pin the root to begin the search so it is already cached!

### ANNSearchDetail
* Parameters:
  + VectorData[in]: query
  + uint8[in]: k
  + uint8[in]: internal_span
  + uint8[in]: leaf_span
  + uint8[in]: start_level
  + uint8[in]: end_level -> this is the level that we want to get as the result of the search
  + SortedList<{VectorID, Version, Dist}>[in/out]: layers
  + Vertex*[in]: pinned_root_version
```
same as single node?
```