# server/core/universe/world/meta/BlockStateModule$LegacyLateInitBlockStateSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/meta/BlockStateModule$LegacyLateInitBlockStateSystem.java`

## Types

### class `LegacyLateInitBlockStateSystem`

```java
public class LegacyLateInitBlockStateSystem extends BlockState> /* */ extends EntityTickingSystem<ChunkStore> /* */ implements DisableProcessingAssert /* */ implements DisableProcessingAssert /* */
```

#### Fields

- `int blockIndex`
- `BlockState blockState`
- `BlockModule.BlockStateInfo blockStateInfoComponent`
- `BlockType blockType`
- `Store<ChunkStore> chunkStore`
- `T> componentType`
- `HytaleLogger LOGGER`  
  _final_
- `Query<ChunkStore> query`  
  _final_
- `World world`
- `WorldChunk worldChunkComponent`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `catch(Exception throwable)`
- **ctor** `firstSet()`
- **ctor** `forEnclosingClass()`
- **ctor** `getAsset(blockIndex)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getComponent(index, this.componentType)`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **method** `public LegacyLateInitBlockStateSystem(ComponentType<ChunkStore, T> componentType)`
- **ctor** `log("Removing invalid block state %s", blockState)`
- **ctor** `log("Exception while re-init BlockState! Removing!! %s", blockState)`
- **ctor** `set(true)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `String toString()`  
  _public_

