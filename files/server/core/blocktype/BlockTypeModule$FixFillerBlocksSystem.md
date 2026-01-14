# server/core/blocktype/BlockTypeModule$FixFillerBlocksSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/blocktype/BlockTypeModule$FixFillerBlocksSystem.java`

## Types

### class `FixFillerBlocksSystem`

```java
class FixFillerBlocksSystem extends RefSystem<ChunkStore> /* */ implements DisableProcessingAssert /* */ implements DisableProcessingAssert /* */
```

#### Fields

- `LocalCachedChunkAccessor accessor`
- `BlockChunk blockChunk`
- `int blockId`
- `int blockId`
- `BlockType blockType`
- `BlockType blockType`
- `BlockType> blockTypeAssetMap`
- `WorldChunk chunk`
- `WorldChunk chunkIfInMemory`
- `WorldChunk> COMPONENT_TYPE`
- `BlockBoundingBoxes> hitboxAssetMap`
- `int i`
- `WorldChunk neighbourChunk`
- `BlockSection neighbourSection`
- `int rotation`
- `int rotation`
- `BlockSection section`
- `int sectionIndex`
- `int sectionYBlock`
- `boolean skipInsideSection`
- `World world`
- `int worldX`
- `int worldZ`
- `int x`
- `int y`
- `int yInSection`
- `int z`
- `int z`

#### Methods / Constructors

- **method** `void fixFillerFor(@Nonnull World world, @Nonnull WorldChunk chunk)`  
  _static_
- **ctor** `for(int x = -1; x < 2; x++)`
- **ctor** `for(int z = -1; z < 2; z++)`
- **ctor** `for(int sectionIndex = 0; sectionIndex < 10; sectionIndex++)`
- **ctor** `for(int yInSection = 0; yInSection < 32; yInSection++)`
- **ctor** `for(int i = -1; i < 33; i++)`
- **ctor** `for(int z = -1; z < 33; z++)`
- **ctor** `get(i, y, z)`
- **ctor** `get(i, y, z)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getBlockChunk()`
- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getRotationIndex(i, y, z)`
- **ctor** `getRotationIndex(i, y, z)`
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getSectionAtIndex(sectionIndex)`
- **ctor** `getWorld()`
- **ctor** `if(x != 0 || z != 0)`
- **ctor** `if(i < 0 || i >= 32 || y < 0 || y >= 320 || z < 0 || z >= 32)`
- **ctor** `if(neighbourChunk != null)`
- **ctor** `if(blockId != 0)`
- **method** `else if(!skipInsideSection)`
- **ctor** `if(blockId != 0)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `overwrite(chunkIfInMemory)`

