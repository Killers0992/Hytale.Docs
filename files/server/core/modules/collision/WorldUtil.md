# server/core/modules/collision/WorldUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/WorldUtil.java`

## Types

### class `WorldUtil`

```java
final class WorldUtil
```

#### Fields

- `BlockType> assetMap`
- `BlockType> assetMap`
- `BlockChunk blockChunkComponent`
- `int blockId`
- `int blockId`
- `int blockId`
- `int blockId`
- `int blockId`
- `BlockSection blockSection`
- `BlockSection blockSection`
- `BlockSection blockSection`
- `BlockType blockType`
- `BlockType blockType`
- `BlockType blockType`
- `BlockType blockType`
- `BlockType blockType`
- `BlockType blockTypeAsset`
- `String blockTypeKey`
- `BlockMaterial blockTypeMaterial`
- `int blockX`
- `int blockY`
- `int blockZ`
- `BlockBoundingBoxes boundingBoxes`
- `BlockBoundingBoxes boundingBoxes`
- `ChunkColumn chunkColumnComponent`
- `BlockSection chunkSection`
- `BlockSection chunkSection`
- `int filler`
- `int filler`
- `int filler`
- `int fillerX`
- `int fillerY`
- `int fillerZ`
- `Fluid fluid`
- `int fluidId`
- `int fluidId`
- `int fluidId`
- `int fluidId`
- `FluidSection fluidSectionComponent`
- `FluidSection fluidSectionComponent`
- `FluidSection fluidSectionComponent`
- `FluidSection fluidSectionComponent`
- `int indexSection`
- `int indexSection`
- `BlockMaterial materialLowerBlock`
- `double relativeY`
- `BlockBoundingBoxes.RotatedVariantBoxes rotatedBoxes`
- `BlockBoundingBoxes.RotatedVariantBoxes rotatedBoxes`
- `int rotation`
- `int sectionCount`
- `Ref<ChunkStore> sectionRef`
- `Ref<ChunkStore> sectionRef`
- `Ref<ChunkStore> sectionRef`
- `Ref<ChunkStore> sectionRef`
- `return startY`
- `return y`
- `return y`
- `int yBottom`
- `return yFail`
- `return yFail`
- `double yTest`
- `int yTop`

#### Methods / Constructors

- **method** `int findFarthestEmptySpaceAbove(@Nonnull ComponentAccessor<ChunkStore> chunkStore, @Nonnull ChunkColumn chunkColumnComponent, @Nonnull BlockChunk blockChunkComponent, int x, int y, int z, int yFail)`  
  _static_
- **method** `int findFarthestEmptySpaceBelow(@Nonnull ComponentAccessor<ChunkStore> chunkStore, @Nonnull ChunkColumn chunkColumnComponent, @Nonnull BlockChunk blockChunkComponent, int x, int y, int z, int yFail)`  
  _static_
- **method** `int findFluidBlock(@Nonnull ComponentAccessor<ChunkStore> chunkStore, @Nonnull ChunkColumn chunkColumnComponent, @Nonnull BlockChunk blockChunkComponent, int x, int y, int z, boolean allowBubble)`  
  _static_
- **ctor** `findFluidBlock(chunkStore, chunkColumnComponent, blockChunkComponent, x, startY, z, true)`
- **ctor** `floor(x)`
- **ctor** `floor(y)`
- **ctor** `floor(z)`
- **ctor** `get(blockX, blockY, blockZ)`
- **ctor** `get(rotation)`
- **ctor** `get(rotation)`
- **ctor** `get(x, y++, z)`
- **ctor** `get(x, startY + 1, z)`
- **ctor** `get(x, y--, z)`
- **ctor** `get(x, y++, z)`
- **ctor** `getAsset(fluidId)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(blockTypeKey)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getFiller(blockX, blockY, blockZ)`
- **ctor** `getFiller(x, y, z)`
- **ctor** `getFiller(x, y, z)`
- **ctor** `getFluidId(x, y, z)`
- **ctor** `getFluidId(blockX, blockY, blockZ)`
- **method** `int getFluidIdAtPosition(@Nonnull ComponentAccessor<ChunkStore> chunkStore, @Nonnull ChunkColumn chunkColumnComponent, int x, int y, int z)`  
  _static_
- **ctor** `getFluidIdAtPosition(chunkStore, chunkColumnComponent, x, startY + 1, z)`
- **ctor** `getId()`
- **ctor** `getMaterial()`
- **method** `long getPackedMaterialAndFluidAtPosition(@Nonnull Ref<ChunkStore> chunkRef, @Nonnull ComponentAccessor<ChunkStore> chunkStore, double x, double y, double z)`  
  _static_
- **ctor** `getRotationIndex(blockX, blockY, blockZ)`
- **ctor** `getSection(indexSection)`
- **ctor** `getSection(indexSection)`
- **ctor** `getSectionAtBlockY(blockY)`
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getSectionAtBlockY(startY + 1)`
- **ctor** `getSectionAtIndex(indexSection)`
- **ctor** `getSectionAtIndex(indexSection)`
- **ctor** `getSectionCount()`
- **method** `int getWaterLevel(@Nonnull ComponentAccessor<ChunkStore> chunkStore, @Nonnull ChunkColumn chunkColumnComponent, @Nonnull BlockChunk blockChunkComponent, int x, int z, int startY)`  
  _static_
- **ctor** `if(y < 0 || y >= 320)`
- **ctor** `if(fluidSectionComponent == null)`
- **ctor** `if(y < 0.0D || y >= 320.0D)`
- **ctor** `if(chunkColumnComponent == null)`
- **ctor** `if(blockChunkComponent == null)`
- **ctor** `if(fluidSectionComponent != null)`
- **ctor** `if(fluidId != 0)`
- **ctor** `if(fluid != null)`
- **ctor** `if(blockId == 0)`
- **ctor** `if(blockTypeAsset == null)`
- **ctor** `if(boundingBoxes == null)`
- **method** `else if(blockTypeMaterial == BlockMaterial.Solid)`
- **ctor** `if(boundingBoxes == null)`
- **ctor** `if(y < 0 || y >= 320)`
- **ctor** `if(y == 320 || !allowBubble)`
- **ctor** `if(materialLowerBlock != BlockMaterial.Solid || y == 320)`
- **ctor** `if(startY == -1)`
- **ctor** `if(blockType == null)`
- **ctor** `if(y < 0)`
- **ctor** `if(y >= 320)`
- **ctor** `if(y <= 0)`
- **ctor** `if(blockId == 0 && fluidId != 0)`
- **ctor** `if(y >= 320)`
- **ctor** `if(y < 0)`
- **ctor** `if(y >= 320)`
- **ctor** `if(blockId == 0 && fluidId == 0)`
- **ctor** `indexSection(y)`
- **ctor** `indexSection(y)`
- **method** `boolean isEmptyOnlyBlock(@Nonnull BlockType blockType, int fluidId)`  
  _static_
- **method** `boolean isFluidOnlyBlock(@Nonnull BlockType blockType, int fluidId)`  
  _static_
- **method** `boolean isSolidOnlyBlock(@Nonnull BlockType blockType, int fluidId)`  
  _static_
- **ctor** `unpackX(filler)`
- **ctor** `unpackY(filler)`
- **ctor** `unpackZ(filler)`
- **ctor** `while(startY + 1 < 320)`
- **ctor** `while(indexSection >= 0)`
- **ctor** `while(y >= yBottom)`
- **ctor** `while(indexSection < sectionCount)`
- **ctor** `while(y < yTop)`

