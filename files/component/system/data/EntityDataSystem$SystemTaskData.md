# component/system/data/EntityDataSystem$SystemTaskData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/data/EntityDataSystem$SystemTaskData.java`

## Types

### class `SystemTaskData`

```java
public class SystemTaskData implements IntConsumer /* */
```

#### Fields

- `ArchetypeChunk<ECS_TYPE> archetypeChunk`  
  _private_
- `CommandBuffer<ECS_TYPE> commandBuffer`  
  _private_
- `int i`
- `int parallelTaskSize`
- `< parallelTaskSize`
- `Q query`  
  _private_
- `List<R> results`  
  _final_
- `Store<ECS_TYPE> store`  
  _private_
- `R> system`
- `R>> systemTask`
- `< systemTaskSize`
- `R> taskData`
- `int x`

#### Methods / Constructors

- **method** `void accept(int index)`  
  _public_
- **ctor** `addAll(taskData.results)`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `doInvoke()`
- **ctor** `fetch(index, this.archetypeChunk, this.store, this.commandBuffer, this.query, this.results)`
- **ctor** `for(int x = 0; x < parallelTaskSize; x++)`
- **ctor** `for(int i = 0, systemTaskSize = systemTask.size()`
- **ctor** `get(x)`
- **ctor** `get(i)`
- **ctor** `if(parallelTaskSize > 0)`
- **method** `void init(EntityDataSystem<ECS_TYPE, Q, R> system, ArchetypeChunk<ECS_TYPE> archetypeChunk, Store<ECS_TYPE> store, CommandBuffer<ECS_TYPE> commandBuffer, Q query)`  
  _public_
- **method** `void invokeParallelTask(@Nonnull ParallelTask<SystemTaskData<ECS_TYPE, Q, R>> parallelTask, @Nonnull CommandBuffer<ECS_TYPE> commandBuffer, @Nonnull List<R> results)`
- **ctor** `mergeParallel(commandBuffer)`
- **method** `new ObjectArrayList()`
- **ctor** `setThread()`
- **ctor** `size()`

