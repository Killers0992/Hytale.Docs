# server/core/universe/world/meta/BlockStateModule$LegacyBlockStateRefSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/meta/BlockStateModule$LegacyBlockStateRefSystem.java`

## Types

### class `LegacyBlockStateRefSystem`

```java
public class LegacyBlockStateRefSystem extends BlockState> /* */ extends RefSystem<ChunkStore> /* */ implements DisableProcessingAssert /* */ implements DisableProcessingAssert /* */
```

#### Fields

- `BlockState blockState`
- `WorldChunk chunk`
- `int chunkX`
- `int chunkZ`
- `T> componentType`
- `Holder<ChunkStore> holder`
- `int index`
- `HytaleLogger LOGGER`  
  _final_
- `Vector3i position`
- `World world`
- `WorldChunk worldChunk`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `addEntityHolder(index, holder)`
- **ctor** `forEnclosingClass()`
- **ctor** `getBlockPosition()`
- **ctor** `getChunk()`
- **ctor** `getComponent(ref, this.componentType)`
- **ctor** `getIndex()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `if(chunk == null)`
- **method** `public LegacyBlockStateRefSystem(ComponentType<ChunkStore, T> componentType)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `run(_store -> { /* */ Holder<ChunkStore> holder = _store.removeEntity(ref, RemoveReason.UNLOAD)`
- **ctor** `set(true)`
- **ctor** `setReference(ref)`
- **method** `String toString()`  
  _public_
- **ctor** `xFromBlockInColumn(index)`
- **ctor** `yFromBlockInColumn(index)`
- **ctor** `zFromBlockInColumn(index)`

