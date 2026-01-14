# server/core/universe/world/accessor/IChunkAccessorSync.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/accessor/IChunkAccessorSync.java`

## Types

### interface `IChunkAccessorSync`

```java
public interface IChunkAccessorSync extends BlockAccessor> /* */
```

#### Fields

- `int blockId`
- `WorldChunk chunk`
- `WorldChunk chunk`
- `WorldChunk chunk`
- `int filler`
- `int filler`
- `return null`
- `return null`
- `return position`

#### Methods / Constructors

- **method** `boolean breakBlock(int x, int y, int z, int settings)`  
  _default_
- **ctor** `breakBlock(x, y, z, settings)`
- **ctor** `getAsset(blockId)`
- **method** `BlockPosition getBaseBlock(@Nonnull BlockPosition position)`  
  _default_
- **method** `int getBlock(@Nonnull Vector3i pos)`  
  _default_
- **method** `int getBlock(int x, int y, int z)`  
  _default_
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlock(x, y, z)`
- **method** `Holder<ChunkStore> getBlockComponentHolder(int x, int y, int z)`  
  _default_
- **ctor** `getBlockComponentHolder(x, y, z)`
- **method** `BlockType getBlockType(@Nonnull Vector3i pos)`  
  _default_
- **method** `BlockType getBlockType(int x, int y, int z)`  
  _default_
- **method** `WorldChunk getChunk(long paramLong)`
- **method** `WorldChunk getChunkIfInMemory(long paramLong)`
- **method** `WorldChunk getChunkIfLoaded(long paramLong)`
- **method** `WorldChunk getChunkIfNonTicking(long paramLong)`
- **ctor** `getFiller(x, y, z)`
- **ctor** `getFiller(position.x, position.y, position.z)`
- **method** `WorldChunk getNonTickingChunk(long paramLong)`
- **method** `BlockState getState(int x, int y, int z, boolean followFiller)`  
  _default_
- **ctor** `getState(x, y, z)`
- **ctor** `if(followFiller)`
- **ctor** `if(filler != 0)`
- **ctor** `if(filler != 0)`
- **method** `WorldChunk loadChunkIfInMemory(long paramLong)`
- **method** `void setBlock(int x, int y, int z, String blockTypeKey)`  
  _default_
- **ctor** `setBlock(x, y, z, blockTypeKey, 0)`
- **method** `void setBlock(int x, int y, int z, String blockTypeKey, int settings)`  
  _default_
- **ctor** `setBlock(x, y, z, blockTypeKey, settings)`
- **method** `void setBlockInteractionState(@Nonnull Vector3i blockPosition, @Nonnull BlockType blockType, @Nonnull String state)`  
  _default_
- **ctor** `setBlockInteractionState(blockPosition, blockType, state)`
- **method** `boolean test(int param1Int1, int param1Int2, int param1Int3, BlockType param1BlockType, int param1Int4, int param1Int5)`
- **method** `boolean testBlockTypes(int x, int y, int z, @Nonnull BlockType blockTypeToTest, int rotation, @Nonnull TestBlockFunction predicate)`  
  _default_
- **ctor** `testBlockTypes(x, y, z, blockTypeToTest, rotation, predicate)`
- **method** `boolean testPlaceBlock(int x, int y, int z, @Nonnull BlockType blockTypeToTest, int rotation)`  
  _default_
- **ctor** `testPlaceBlock(x, y, z, blockTypeToTest, rotation)`
- **method** `boolean testPlaceBlock(int x, int y, int z, @Nonnull BlockType blockTypeToTest, int rotation, @Nonnull TestBlockFunction predicate)`  
  _default_
- **ctor** `testPlaceBlock(x, y, z, blockTypeToTest, rotation, predicate)`
- **ctor** `unpackX(filler)`
- **ctor** `unpackY(filler)`
- **ctor** `unpackZ(filler)`

### interface `TestBlockFunction`

```java
static interface TestBlockFunction
```

#### Methods / Constructors

- **method** `boolean test(int param1Int1, int param1Int2, int param1Int3, BlockType param1BlockType, int param1Int4, int param1Int5)`

