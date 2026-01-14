# component/system/tick/EntityTickingSystem$SystemTaskData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/tick/EntityTickingSystem$SystemTaskData.java`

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

