# component/system/data/EntityDataSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/data/EntityDataSystem.java`

## Types

### class `EntityDataSystem`

```java
abstract class EntityDataSystem extends ArchetypeDataSystem<ECS_TYPE, Q, R> /* */
```

#### Fields

- `ArchetypeChunk<ECS_TYPE> archetypeChunk`  
  _private_
- `< archetypeChunkSize`
- `CommandBuffer<ECS_TYPE> commandBuffer`  
  _private_
- `return false`
- `int i`
- `int i`
- `int index`
- `int parallelTaskSize`
- `< parallelTaskSize`
- `Q query`  
  _private_
- `List<R> results`  
  _final_
- `int size`
- `Store<ECS_TYPE> store`  
  _private_
- `R> system`
- `?>> systemTask`
- `R>> systemTask`
- `< systemTaskSize`
- `< systemTaskSize`
- `?>> task`
- `R> taskData`
- `int x`

#### Methods / Constructors

- **method** `void accept(int index)`  
  _public_
- **ctor** `addAll(taskData.results)`
- **ctor** `appendTask()`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `doFetch(this, archetypeChunk, store, commandBuffer, query, results)`
- **method** `void doFetch(@Nonnull EntityDataSystem<ECS_TYPE, Q, R> system, @Nonnull ArchetypeChunk<ECS_TYPE> archetypeChunk, @Nonnull Store<ECS_TYPE> store, @Nonnull CommandBuffer<ECS_TYPE> commandBuffer, Q query, List<R> results)`
- **ctor** `doInvoke()`
- **method** `void fetch(@Nonnull ArchetypeChunk<ECS_TYPE> archetypeChunk, @Nonnull Store<ECS_TYPE> store, @Nonnull CommandBuffer<ECS_TYPE> commandBuffer, Q query, List<R> results)`  
  _public_
- **method** `void fetch(int paramInt, ArchetypeChunk<ECS_TYPE> paramArchetypeChunk, Store<ECS_TYPE> paramStore, CommandBuffer<ECS_TYPE> paramCommandBuffer, Q paramQ, List<R> paramList)`  
  _abstract_
- **ctor** `fetch(index, archetypeChunk, store, commandBuffer, query, results)`
- **ctor** `fetch(index, this.archetypeChunk, this.store, this.commandBuffer, this.query, this.results)`
- **ctor** `for(int i = 0, systemTaskSize = systemTask.size()`
- **ctor** `for(int index = 0, archetypeChunkSize = archetypeChunk.size()`
- **ctor** `for(int x = 0; x < parallelTaskSize; x++)`
- **ctor** `for(int i = 0, systemTaskSize = systemTask.size()`
- **ctor** `get(x)`
- **ctor** `get(i)`
- **ctor** `getFetchTask()`
- **ctor** `if(parallelTaskSize > 0)`
- **ctor** `init(0, size)`
- **method** `void init(EntityDataSystem<ECS_TYPE, Q, R> system, ArchetypeChunk<ECS_TYPE> archetypeChunk, Store<ECS_TYPE> store, CommandBuffer<ECS_TYPE> commandBuffer, Q query)`  
  _public_
- **method** `void invokeParallelTask(@Nonnull ParallelTask<SystemTaskData<ECS_TYPE, Q, R>> parallelTask, @Nonnull CommandBuffer<ECS_TYPE> commandBuffer, @Nonnull List<R> results)`
- **method** `boolean isParallel()`  
  _public_
- **ctor** `mergeParallel(commandBuffer)`
- **method** `new ObjectArrayList()`
- **ctor** `setThread()`
- **ctor** `size()`
- **ctor** `size()`

### class `SystemTaskData`

```java
static class SystemTaskData implements IntConsumer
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

