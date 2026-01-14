# server/core/universe/world/accessor/BlockAccessor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/accessor/BlockAccessor.java`

## Types

### interface `BlockAccessor`

```java
public interface BlockAccessor
```

#### Fields

- `BlockType> assetMap`
- `int block`
- `int blockX`
- `int blockY`
- `int blockZ`
- `BlockAccessor chunk`
- `int currentRotation`
- `String currentState`
- `return false`
- `int filler`
- `int index`
- `int index`
- `String key`
- `BlockType newState`
- `int otherRotation`
- `BlockType placedBlockType`
- `int rotationIndex`
- `boolean sameChunk`
- `int setBlockSettings`
- `int settings`
- `return true`
- `int worldX`
- `int worldX`
- `int worldZ`
- `int worldZ`

#### Methods / Constructors

- **method** `boolean breakBlock(int x, int y, int z, int filler, int settings)`  
  _default_
- **method** `boolean breakBlock(int x, int y, int z)`  
  _default_
- **method** `return breakBlock(x, y, z, 0)`
- **method** `boolean breakBlock(int x, int y, int z, int settings)`  
  _default_
- **method** `return breakBlock(x, y, z, 0, settings)`
- **ctor** `getAsset(originalBlockTypeKey)`
- **ctor** `getAssetMap()`
- **method** `int getBlock(@Nonnull Vector3i pos)`  
  _default_
- **ctor** `getBlock(blockX, blockY, blockZ)`
- **ctor** `getBlock(blockX, blockY, blockZ)`
- **method** `int getBlock(int paramInt1, int paramInt2, int paramInt3)`
- **method** `Holder<ChunkStore> getBlockComponentHolder(int paramInt1, int paramInt2, int paramInt3)`
- **ctor** `getBlockForState(state)`
- **method** `BlockType getBlockType(int x, int y, int z)`  
  _default_
- **method** `BlockType getBlockType(@Nonnull Vector3i block)`  
  _default_
- **method** `ChunkAccessor getChunkAccessor()`
- **ctor** `getCurrentInteractionState(blockType)`
- **method** `String getCurrentInteractionState(@Nonnull BlockType blockType)`  
  _static_
- **ctor** `getFiller(blockX, blockY, blockZ)`
- **ctor** `getFiller(blockX, blockY, blockZ)`
- **method** `int getFiller(int paramInt1, int paramInt2, int paramInt3)`
- **method** `int getFluidId(int paramInt1, int paramInt2, int paramInt3)`
- **method** `byte getFluidLevel(int paramInt1, int paramInt2, int paramInt3)`
- **ctor** `getId()`
- **ctor** `getIndex(blockTypeKey)`
- **ctor** `getIndex(key)`
- **method** `RotationTuple getRotation(int x, int y, int z)`  
  _default_
- **ctor** `getRotationIndex(blockX, blockY, blockZ)`
- **ctor** `getRotationIndex(blockX, blockY, blockZ)`
- **ctor** `getRotationIndex(x, y, z)`
- **method** `int getRotationIndex(int paramInt1, int paramInt2, int paramInt3)`
- **method** `BlockState getState(int paramInt1, int paramInt2, int paramInt3)`
- **method** `int getSupportValue(int paramInt1, int paramInt2, int paramInt3)`
- **method** `int getX()`
- **method** `int getZ()`
- **ctor** `if(sameChunk)`
- **method** `new IllegalArgumentException("Unknown key! " + blockTypeKey)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **ctor** `index()`
- **ctor** `isSameChunk(worldX, worldZ, blockX, blockZ)`
- **method** `boolean isTicking(int paramInt1, int paramInt2, int paramInt3)`
- **method** `boolean placeBlock(int x, int y, int z, String originalBlockTypeKey, @Nonnull Rotation yaw, @Nonnull Rotation pitch, @Nonnull Rotation roll, int settings)`  
  _default_
- **method** `boolean placeBlock(int x, int y, int z, String originalBlockTypeKey, @Nonnull RotationTuple rotationTuple, int settings, boolean validatePlacement)`  
  _default_
- **method** `boolean placeBlock(int x, int y, int z, String blockTypeKey, @Nonnull Rotation yaw, @Nonnull Rotation pitch, @Nonnull Rotation roll)`  
  _default_
- **method** `return placeBlock(x, y, z, blockTypeKey, yaw, pitch, roll, 0)`
- **method** `boolean setBlock(int x, int y, int z, int id, BlockType blockType)`  
  _default_
- **method** `return setBlock(x, y, z, id, blockType, 0, 0, 0)`
- **method** `boolean setBlock(int x, int y, int z, String blockTypeKey)`  
  _default_
- **method** `return setBlock(x, y, z, blockTypeKey, 0)`
- **method** `boolean setBlock(int x, int y, int z, String blockTypeKey, int settings)`  
  _default_
- **method** `return setBlock(x, y, z, index, settings)`
- **method** `boolean setBlock(int x, int y, int z, int id)`  
  _default_
- **method** `return setBlock(x, y, z, id, 0)`
- **method** `boolean setBlock(int x, int y, int z, int id, int settings)`  
  _default_
- **method** `boolean setBlock(int x, int y, int z, @Nonnull BlockType blockType)`  
  _default_
- **method** `return setBlock(x, y, z, blockType, 0)`
- **method** `boolean setBlock(int x, int y, int z, @Nonnull BlockType blockType, int settings)`  
  _default_
- **method** `return setBlock(x, y, z, index, blockType, 0, 0, settings)`
- **method** `return setBlock(x, y, z, 0, BlockType.EMPTY, 0, 0, settings)`
- **method** `boolean setBlock(int paramInt1, int paramInt2, int paramInt3, int paramInt4, BlockType paramBlockType, int paramInt5, int paramInt6, int paramInt7)`
- **method** `void setBlockInteractionState(@Nonnull Vector3i blockPosition, @Nonnull BlockType blockType, @Nonnull String state)`  
  _default_
- **ctor** `setBlockInteractionState(blockPosition.x, blockPosition.y, blockPosition.z, blockType, state, false)`
- **method** `void setBlockInteractionState(int x, int y, int z, @Nonnull BlockType blockType, @Nonnull String state, boolean force)`  
  _default_
- **method** `void setState(int x, int y, int z, BlockState state)`  
  _default_
- **ctor** `setState(x, y, z, state, true)`
- **method** `void setState(int paramInt1, int paramInt2, int paramInt3, BlockState paramBlockState, boolean paramBoolean)`
- **method** `boolean setTicking(int paramInt1, int paramInt2, int paramInt3, boolean paramBoolean)`
- **ctor** `test(blockX, blockY, blockZ)`
- **method** `boolean testBlocks(int x, int y, int z, @Nonnull BlockType blockTypeToTest, int rotation, @Nonnull TriIntPredicate predicate)`  
  _default_
- **method** `boolean testBlockTypes(int x, int y, int z, @Nonnull BlockType blockTypeToTest, int rotation, @Nonnull IChunkAccessorSync.TestBlockFunction predicate)`  
  _default_
- **method** `boolean testPlaceBlock(int x, int y, int z, @Nonnull BlockType blockTypeToTest, int rotationIndex)`  
  _default_
- **method** `boolean testPlaceBlock(int x, int y, int z, @Nonnull BlockType blockTypeToTest, int rotationIndex, @Nonnull IChunkAccessorSync.TestBlockFunction filter)`  
  _default_
- **ctor** `unpackX(filler)`
- **ctor** `unpackY(filler)`
- **ctor** `unpackZ(filler)`

