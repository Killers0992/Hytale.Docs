# component/system/tick/EntityTickingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/tick/EntityTickingSystem.java`

## Types

### class `EntityTickingSystem`

```java
abstract class EntityTickingSystem extends ArchetypeTickingSystem<ECS_TYPE> /* */
```

#### Fields

- `ArchetypeChunk<ECS_TYPE> archetypeChunk`  
  _private_
- `int archetypeChunkSize`
- `< archetypeChunkSize`
- `CommandBuffer<ECS_TYPE> commandBuffer`  
  _private_
- `float dt`  
  _private_
- `return false`
- `return false`
- `int i`
- `int i`
- `int index`
- `int parallelTaskSize`
- `< parallelTaskSize`
- `Store<ECS_TYPE> store`  
  _private_
- `EntityTickingSystem<ECS_TYPE> system`  
  _private_
- `ParallelRangeTask<SystemTaskData<ECS_TYPE>> systemTask`
- `ParallelRangeTask<SystemTaskData<ECS_TYPE>> systemTask`
- `< systemTaskSize`
- `< systemTaskSize`
- `ParallelTask<SystemTaskData<ECS_TYPE>> task`
- `SystemTaskData<ECS_TYPE> taskData`
- `int x`

#### Methods / Constructors

- **method** `void accept(int index)`  
  _public_
- **ctor** `appendTask()`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `doInvoke()`
- **ctor** `doTick(this, dt, archetypeChunk, store, commandBuffer)`
- **method** `void doTick(@Nonnull EntityTickingSystem<ECS_TYPE> system, float dt, @Nonnull ArchetypeChunk<ECS_TYPE> archetypeChunk, @Nonnull Store<ECS_TYPE> store, @Nonnull CommandBuffer<ECS_TYPE> commandBuffer)`
- **ctor** `for(int i = 0, systemTaskSize = systemTask.size()`
- **ctor** `for(int x = 0; x < parallelTaskSize; x++)`
- **ctor** `for(int i = 0, systemTaskSize = systemTask.size()`
- **ctor** `get(x)`
- **ctor** `get(i)`
- **ctor** `getParallelTask()`
- **ctor** `init(0, archetypeChunkSize)`
- **method** `void init(EntityTickingSystem<ECS_TYPE> system, float dt, ArchetypeChunk<ECS_TYPE> archetypeChunk, Store<ECS_TYPE> store, CommandBuffer<ECS_TYPE> commandBuffer)`  
  _public_
- **method** `void invokeParallelTask(@Nonnull ParallelTask<SystemTaskData<ECS_TYPE>> parallelTask, @Nonnull CommandBuffer<ECS_TYPE> commandBuffer)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean maybeUseParallel(int archetypeChunkSize, int taskCount)`  
  _static_
- **ctor** `mergeParallel(commandBuffer)`
- **ctor** `return(taskCount > 0 || archetypeChunkSize > ParallelRangeTask.PARALLELISM)`
- **ctor** `setThread()`
- **ctor** `size()`
- **ctor** `size()`
- **method** `void tick(float dt, @Nonnull ArchetypeChunk<ECS_TYPE> archetypeChunk, @Nonnull Store<ECS_TYPE> store, @Nonnull CommandBuffer<ECS_TYPE> commandBuffer)`  
  _public_
- **method** `void tick(float paramFloat, int paramInt, @Nonnull ArchetypeChunk<ECS_TYPE> paramArchetypeChunk, @Nonnull Store<ECS_TYPE> paramStore, @Nonnull CommandBuffer<ECS_TYPE> paramCommandBuffer)`  
  _abstract_
- **ctor** `tick(dt, index, archetypeChunk, store, commandBuffer)`
- **ctor** `tick(this.dt, index, this.archetypeChunk, this.store, this.commandBuffer)`
- **method** `boolean useParallel(int archetypeChunkSize, int taskCount)`  
  _static_

### class `SystemTaskData`

```java
static class SystemTaskData implements IntConsumer
```

#### Fields

- `ArchetypeChunk<ECS_TYPE> archetypeChunk`  
  _private_
- `CommandBuffer<ECS_TYPE> commandBuffer`  
  _private_
- `float dt`  
  _private_
- `int i`
- `int parallelTaskSize`
- `< parallelTaskSize`
- `Store<ECS_TYPE> store`  
  _private_
- `EntityTickingSystem<ECS_TYPE> system`  
  _private_
- `ParallelRangeTask<SystemTaskData<ECS_TYPE>> systemTask`
- `< systemTaskSize`
- `SystemTaskData<ECS_TYPE> taskData`
- `int x`

#### Methods / Constructors

- **method** `void accept(int index)`  
  _public_
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `doInvoke()`
- **ctor** `for(int x = 0; x < parallelTaskSize; x++)`
- **ctor** `for(int i = 0, systemTaskSize = systemTask.size()`
- **ctor** `get(x)`
- **ctor** `get(i)`
- **method** `void init(EntityTickingSystem<ECS_TYPE> system, float dt, ArchetypeChunk<ECS_TYPE> archetypeChunk, Store<ECS_TYPE> store, CommandBuffer<ECS_TYPE> commandBuffer)`  
  _public_
- **method** `void invokeParallelTask(@Nonnull ParallelTask<SystemTaskData<ECS_TYPE>> parallelTask, @Nonnull CommandBuffer<ECS_TYPE> commandBuffer)`
- **ctor** `mergeParallel(commandBuffer)`
- **ctor** `setThread()`
- **ctor** `size()`
- **ctor** `tick(this.dt, index, this.archetypeChunk, this.store, this.commandBuffer)`

