# builtin/blocktick/system/MergeWaitingBlocksSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blocktick/system/MergeWaitingBlocksSystem.java`

## Types

### class `MergeWaitingBlocksSystem`

```java
public class MergeWaitingBlocksSystem extends RefSystem<ChunkStore>
```

#### Fields

- `BlockChunk blockChunk`
- `WorldChunk chunk`
- `ChunkStore chunkStore`
- `WorldChunk> COMPONENT_TYPE`
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getExternalData()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `mergeTickingBlocks(chunkStore, x - 1, z)`
- **ctor** `mergeTickingBlocks(chunkStore, x + 1, z)`
- **ctor** `mergeTickingBlocks(chunkStore, x, z - 1)`
- **ctor** `mergeTickingBlocks(chunkStore, x, z + 1)`
- **method** `void mergeTickingBlocks(@Nonnull ChunkStore store, int x, int z)`  
  _static_
- **ctor** `mergeTickingBlocks()`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_

