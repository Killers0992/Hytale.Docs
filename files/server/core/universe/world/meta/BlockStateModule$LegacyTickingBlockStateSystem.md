# server/core/universe/world/meta/BlockStateModule$LegacyTickingBlockStateSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/meta/BlockStateModule$LegacyTickingBlockStateSystem.java`

## Types

### class `LegacyTickingBlockStateSystem`

```java
public class LegacyTickingBlockStateSystem extends BlockState> /* */ extends EntityTickingSystem<ChunkStore> /* */ implements DisableProcessingAssert, MetricSystem<ChunkStore> /* */ implements DisableProcessingAssert, MetricSystem<ChunkStore> /* */
```

#### Fields

- `BlockState blockState`
- `T> componentType`
- `HytaleLogger LOGGER`  
  _final_
- `MetricsRegistry<LegacyTickingBlockStateSystem<?>> METRICS_REGISTRY`  
  _final_

#### Methods / Constructors

- **ctor** `catch(Throwable throwable)`
- **ctor** `forEnclosingClass()`
- **ctor** `getComponent(index, this.componentType)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `public LegacyTickingBlockStateSystem(ComponentType<ChunkStore, T> componentType)`
- **ctor** `log("Exception while ticking BlockState! Removing!! %s", blockState)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `tick(dt, index, archetypeChunk, store, commandBuffer)`
- **method** `MetricResults toMetricResults(Store<ChunkStore> store)`  
  _public_
- **ctor** `toMetricResults(this)`
- **method** `String toString()`  
  _public_

