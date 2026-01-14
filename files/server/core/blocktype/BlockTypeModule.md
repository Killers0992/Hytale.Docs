# server/core/blocktype/BlockTypeModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/blocktype/BlockTypeModule.java`

## Types

### class `BlockTypeModule`

```java
public class BlockTypeModule extends JavaPlugin
```

#### Fields

- `LocalCachedChunkAccessor accessor`
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `BlockChunk blockChunk`
- `BlockChunk blockChunk`
- `BlockChunk blockChunk`
- `int blockId`
- `int blockId`
- `int blockId`
- `int blockId`
- `int blockId`
- `int blockId`
- `BlockPhysics> blockPhysicsComponentType`
- `BlockState blockState`
- `BlockType blockType`
- `BlockType blockType`
- `BlockType blockType`
- `return blockType`
- `BlockType blockType`
- `BlockType blockType`
- `BlockType blockType`
- `BlockType blockType1`
- `BlockType> blockTypeAssetMap`
- `BlockType> blockTypeAssetMap`
- `BlockType> blockTypeAssetMap`
- `String blockTypeKey`
- `String blockTypeKey`
- `int blockX`
- `int blockX`
- `int blockX`
- `int blockY`
- `int blockY`
- `int blockY`
- `int blockZ`
- `int blockZ`
- `int blockZ`
- `WorldChunk chunk`
- `WorldChunk chunk`
- `WorldChunk chunk`
- `WorldChunk chunkIfInMemory`
- `ChunkColumn column`
- `ChunkColumn column`
- `ChunkColumn column`
- `WorldChunk> COMPONENT_TYPE`
- `int currentFiller`
- `int currentRotation`
- `String DEBUG_CUBE_TEXTURE_DOWN`  
  _final_
- `String DEBUG_CUBE_TEXTURE_EAST`  
  _final_
- `String DEBUG_CUBE_TEXTURE_NORTH`  
  _final_
- `String DEBUG_CUBE_TEXTURE_SOUTH`  
  _final_
- `String DEBUG_CUBE_TEXTURE_UP`  
  _final_
- `String DEBUG_CUBE_TEXTURE_WEST`  
  _final_
- `String DEBUG_MODEL_BLOCK_TEXTURE`  
  _final_
- `String DEBUG_MODEL_ENTITY_TEXTURE`  
  _final_
- `String DEBUG_MODEL_MODEL`  
  _final_
- `Set<Dependency<ChunkStore>> DEPENDENCIES`  
  _final_
- `return false`
- `int filler`
- `int filler`
- `int filler`
- `BlockAccessor fillerOriginChunk`
- `int finalX`
- `int finalY`
- `int finalZ`
- `BlockBoundingBoxes> hitboxAssetMap`
- `BlockBoundingBoxes> hitboxAssetMap`
- `Holder<ChunkStore> holder`
- `Holder<ChunkStore> holder`
- `int i`
- `int i`
- `int i`
- `int i`
- `int indexBlock`
- `BlockTypeModule instance`  
  _static_
- `return instance`
- `int j`
- `int j`
- `int k`
- `BlockSection[] legacySections`
- `int m`
- `PluginManifest MANIFEST`  
  _final_
- `BlockType neighbourBlockType`
- `BlockAccessor neighbourChunk`
- `WorldChunk neighbourChunk`
- `BlockSection neighbourSection`
- `int newFiller`
- `return null`
- `int originBlockId`
- `int originBlockId`
- `BlockType originBlockType`
- `BlockType originBlockType`
- `int originX`
- `int originX`
- `int originY`
- `int originY`
- `int originZ`
- `int originZ`
- `BlockSection paletteSection`
- `BlockPhysics phys`
- `Vector3i position`
- `Query<ChunkStore> QUERY`  
  _final_
- `int rotation`
- `int rotation`
- `int rotation`
- `BlockSection section`
- `BlockSection section`
- `BlockSection section`
- `Holder<ChunkStore> section`
- `int sectionIndex`
- `int sectionIndex`
- `int sectionIndex`
- `int sectionY`
- `int sectionYBlock`
- `int sectionYBlock`
- `int sectionYBlock`
- `int SET_BLOCK_SETTINGS`  
  _final_
- `boolean skipInsideSection`
- `StateData state`
- `ThreadLocal<BlockType[]> TEMP_BLOCKS`  
  _final_
- `BlockType[] tempBlocks`
- `World world`
- `int worldX`
- `int worldX`
- `int worldX`
- `int worldZ`
- `int worldZ`
- `int worldZ`
- `int x`
- `int x`
- `int x`
- `int y`
- `int y`
- `int y`
- `int yInSection`
- `int z`
- `int z`
- `int z`
- `int z`

#### Methods / Constructors

- **method** `public BlockTypeModule(@Nonnull JavaPluginInit init)`
- **ctor** `breakBlock(finalX, finalY, finalZ, 157)`
- **ctor** `breakBlock(finalX, finalY, finalZ, 157)`
- **method** `void breakOrSetFillerBlocks(@Nonnull BlockTypeAssetMap<String, BlockType> blockTypeAssetMap, @Nonnull IndexedLookupTableAssetMap<String, BlockBoundingBoxes> hitboxAssetMap, @Nonnull ChunkAccessor<?> accessor, @Nonnull BlockAccessor chunk, int finalX, int finalY, int finalZ, @Nonnull BlockType blockType, int rotation)`  
  _static_
- **ctor** `build()`
- **method** `void fixFillerFor(@Nonnull World world, @Nonnull WorldChunk chunk)`  
  _static_
- **ctor** `for(int sectionIndex = 0; sectionIndex < 10; sectionIndex++)`
- **ctor** `for(int sectionY = 0; sectionY < 32; sectionY++)`
- **ctor** `for(int x = 0; x < 32; x++)`
- **ctor** `for(int z = 0; z < 32; z++)`
- **ctor** `for(int sectionIndex = 0; sectionIndex < 10; sectionIndex++)`
- **ctor** `for(int y = 0; y < 32; y++)`
- **ctor** `for(int x = 0; x < 32; x++)`
- **ctor** `for(int z = 0; z < 32; z++)`
- **ctor** `for(int x = -1; x < 2; x++)`
- **ctor** `for(int z = -1; z < 2; z++)`
- **ctor** `for(int sectionIndex = 0; sectionIndex < 10; sectionIndex++)`
- **ctor** `for(int yInSection = 0; yInSection < 32; yInSection++)`
- **ctor** `for(int i = -1; i < 33; i++)`
- **ctor** `for(int z = -1; z < 33; z++)`
- **ctor** `for(int i = 0; i < arrayOfHolder.length; i++)`
- **method** `BlockTypeModule get()`  
  _static_
- **ctor** `get(x, y, z)`
- **ctor** `get()`
- **ctor** `get(blockX, blockY, blockZ)`
- **ctor** `get(i, y, z)`
- **ctor** `get(i, y, z)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(j)`
- **ctor** `getAsset(i)`
- **ctor** `getAsset(originBlockId)`
- **ctor** `getAsset(i)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getBlock(originX, originY, originZ)`
- **ctor** `getBlock(originX, originY, originZ)`
- **ctor** `getBlock(originX, originY, originZ)`
- **ctor** `getBlock(blockX, blockY, blockZ)`
- **ctor** `getBlock(blockX, blockY, blockZ)`
- **ctor** `getBlockChunk()`
- **ctor** `getBlockChunk()`
- **method** `BlockPhysics> getBlockPhysicsComponentType()`
- **ctor** `getBlockType(blockTypeAssetMap, blocks, section, finalX, finalY, finalZ, true)`
- **ctor** `getBlockType(blockTypeAssetMap, blocks, section, blockX, blockY, blockZ, false)`
- **ctor** `getBlockType(blockTypeAssetMap, blocks, section, blockX, blockY, blockZ, false)`
- **method** `BlockType getBlockType(@Nonnull BlockTypeAssetMap<String, BlockType> blockTypeAssetMap, @Nonnull BlockType[] blocks, @Nonnull BlockSection section, int blockX, int blockY, int blockZ, boolean skipEmpty)`  
  _static_
- **ctor** `getChunk()`
- **ctor** `getChunk()`
- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getFiller(x, y, z)`
- **ctor** `getFiller(finalX, finalY, finalZ)`
- **ctor** `getFiller(blockX, blockY, blockZ)`
- **ctor** `getFiller(blockX, blockY, blockZ)`
- **ctor** `getHolder()`
- **ctor** `getHolder()`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getMigratedSections()`
- **method** `BlockType getOriginBlockType(@Nonnull BlockTypeAssetMap<String, BlockType> blockTypeAssetMap, @Nonnull ChunkAccessor<?> accessor, @Nonnull BlockAccessor section, int originX, int originY, int originZ)`  
  _static_
- **ctor** `getOriginBlockType(blockTypeAssetMap, accessor, chunk, originX, originY, originZ)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getRotationIndex(x, y, z)`
- **ctor** `getRotationIndex(blockX, blockY, blockZ)`
- **ctor** `getRotationIndex(blockX, blockY, blockZ)`
- **ctor** `getRotationIndex(i, y, z)`
- **ctor** `getRotationIndex(i, y, z)`
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getSectionAtIndex(sectionIndex)`
- **ctor** `getSectionHolders()`
- **ctor** `getSectionHolders()`
- **ctor** `getSectionHolders()`
- **ctor** `getState()`
- **ctor** `getWorld()`
- **ctor** `if(blockType != null)`
- **ctor** `if(blockX >= 0 && blockX < 32)`
- **ctor** `if(blockY >= 0 && blockY < 320)`
- **ctor** `if(blockZ >= 0 && blockZ < 32)`
- **ctor** `if(originBlockType != null)`
- **ctor** `if(blockType == null)`
- **ctor** `if(blockId == 0)`
- **ctor** `if(filler != 0)`
- **ctor** `if(originX < 0 || originX >= 32 || originY < 0 || originY >= 320 || originZ < 0 || originZ >= 32)`
- **ctor** `if(fillerOriginChunk != null)`
- **ctor** `if(x1 == 0 && y1 == 0 && z1 == 0)`
- **ctor** `if(blockX < 0 || blockX >= 32 || blockY < 0 || blockY >= 320 || blockZ < 0 || blockZ >= 32)`
- **ctor** `if(neighbourChunk == null)`
- **ctor** `if(x != 0 || z != 0)`
- **ctor** `if(i < 0 || i >= 32 || y < 0 || y >= 320 || z < 0 || z >= 32)`
- **ctor** `if(neighbourChunk != null)`
- **ctor** `if(blockId != 0)`
- **method** `else if(!skipInsideSection)`
- **ctor** `if(blockId != 0)`
- **ctor** `if(section != null && paletteSection != null)`
- **ctor** `if(phys != null)`
- **ctor** `indexBlockInColumn(blockX, blockY, blockZ)`
- **method** `boolean isFillerValid(@Nonnull BlockTypeAssetMap<String, BlockType> blockTypeAssetMap, @Nonnull ChunkAccessor<?> accessor, @Nonnull BlockAccessor chunk, @Nonnull BlockType blockType, int filler, int x, int y, int z)`  
  _static_
- **ctor** `markNeedsSaving()`
- **method** `void onChunkPreLoadProcess(@Nonnull ChunkPreLoadProcessEvent event)`  
  _static_
- **method** `void onChunkPreLoadProcessEnsureBlockState(@Nonnull ChunkPreLoadProcessEvent event)`  
  _static_
- **ctor** `onChunksectionPreLoadProcess(chunk, section, sectionIndex, tempBlocks)`
- **method** `void onChunksectionPreLoadProcess(@Nonnull WorldChunk chunk, @Nonnull BlockSection section, int sectionIndex, @Nonnull BlockType[] blocks)`  
  _static_
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `overwrite(chunkIfInMemory)`
- **ctor** `pack(x1, y1, z1)`
- **ctor** `pack(x1, y1, z1)`
- **ctor** `pack(x1, y1, z1)`
- **ctor** `registerComponent(BlockPhysics.class, "BlockPhysics", BlockPhysics.CODEC)`
- **ctor** `setBlock(blockX, blockY, blockZ, blockId, blockType, rotation, newFiller, 157)`
- **ctor** `setBlock(blockX, blockY, blockZ, originBlockId, originBlockType, j, m, 157)`
- **ctor** `setBlock(blockX, blockY, blockZ, originBlockId, originBlockType, currentRotation, filler, 157)`
- **ctor** `setFillerBlocks(blockTypeAssetMap, hitboxAssetMap, accessor, chunk, originX, originY, originZ, blockType, rotation)`
- **ctor** `setFillerBlocks(blockTypeAssetMap, hitboxAssetMap, accessor, chunk, finalX, finalY, finalZ, blockType, rotation)`
- **method** `void setFillerBlocks(@Nonnull BlockTypeAssetMap<String, BlockType> blockTypeAssetMap, @Nonnull IndexedLookupTableAssetMap<String, BlockBoundingBoxes> hitboxAssetMap, @Nonnull ChunkAccessor<?> accessor, @Nonnull BlockAccessor chunk, int finalX, int finalY, int finalZ, @Nonnull BlockType originBlockType, int rotation)`  
  _static_
- **ctor** `setState(x, y, z, blockState)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **ctor** `takeMigratedDecoBlocks()`
- **ctor** `unpackX(filler)`
- **ctor** `unpackX(filler)`
- **ctor** `unpackX(filler)`
- **ctor** `unpackY(filler)`
- **ctor** `unpackY(filler)`
- **ctor** `unpackY(filler)`
- **ctor** `unpackZ(filler)`
- **ctor** `unpackZ(filler)`
- **ctor** `unpackZ(filler)`
- **method** `new Vector3i(x, y, z)`

### class `FixFillerBlocksSystem`

```java
static class FixFillerBlocksSystem extends RefSystem<ChunkStore> implements DisableProcessingAssert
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

### class `MigrateLegacySections`

```java
static class MigrateLegacySections extends ChunkColumnMigrationSystem
```

#### Fields

- `Holder[] arrayOfHolder`
- `BlockChunk blockChunk`
- `ChunkColumn column`
- `Set<Dependency<ChunkStore>> DEPENDENCIES`  
  _final_
- `int i`
- `BlockSection[] legacySections`
- `BlockSection paletteSection`
- `BlockPhysics phys`
- `Query<ChunkStore> QUERY`  
  _final_
- `Holder<ChunkStore> section`

#### Methods / Constructors

- **ctor** `for(int i = 0; i < arrayOfHolder.length; i++)`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getMigratedSections()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getSectionHolders()`
- **ctor** `if(section != null && paletteSection != null)`
- **ctor** `if(phys != null)`
- **ctor** `markNeedsSaving()`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `takeMigratedDecoBlocks()`

