# component/data/ForEachTaskData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/data/ForEachTaskData.java`

## Types

### class `ForEachTaskData`

```java
public class ForEachTaskData implements IntConsumer /* */
```

#### Fields

- `ArchetypeChunk<ECS_TYPE> archetypeChunk`  
  _private_
- `CommandBuffer<ECS_TYPE> commandBuffer`  
  _private_
- `CommandBuffer<ECS_TYPE>> consumer`
- `ForEachTaskData<ECS_TYPE> data`
- `int i`
- `int parallelTaskSize`
- `< parallelTaskSize`
- `ParallelRangeTask<ForEachTaskData<ECS_TYPE>> systemTask`
- `< systemTaskSize`
- `int x`

#### Methods / Constructors

- **method** `void accept(int index)`  
  _public_
- **ctor** `accept(index, this.archetypeChunk, this.commandBuffer)`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `doInvoke()`
- **ctor** `for(int x = 0; x < parallelTaskSize; x++)`
- **ctor** `for(int i = 0, systemTaskSize = systemTask.size()`
- **ctor** `get(x)`
- **ctor** `get(i)`
- **method** `void init(IntBiObjectConsumer<ArchetypeChunk<ECS_TYPE>, CommandBuffer<ECS_TYPE>> consumer, ArchetypeChunk<ECS_TYPE> archetypeChunk, CommandBuffer<ECS_TYPE> commandBuffer)`  
  _public_
- **method** `void invokeParallelTask(@Nonnull ParallelTask<ForEachTaskData<ECS_TYPE>> parallelTask, @Nonnull CommandBuffer<ECS_TYPE> commandBuffer)`
- **ctor** `mergeParallel(commandBuffer)`
- **ctor** `setThread()`
- **ctor** `size()`

