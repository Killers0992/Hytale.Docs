# server/core/universe/world/accessor/EmptyBlockAccessor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/accessor/EmptyBlockAccessor.java`

## Types

### class `EmptyBlockAccessor`

```java
public class EmptyBlockAccessor implements BlockAccessor /* */
```

#### Fields

- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `EmptyBlockAccessor INSTANCE`  
  _final_
- `return null`
- `return null`

#### Methods / Constructors

- **method** `boolean breakBlock(int x, int y, int z, int filler, int settings)`  
  _public_
- **method** `new EmptyBlockAccessor()`
- **method** `int getBlock(int x, int y, int z)`  
  _public_
- **method** `Holder<ChunkStore> getBlockComponentHolder(int x, int y, int z)`  
  _public_
- **method** `ChunkAccessor getChunkAccessor()`  
  _public_
- **method** `int getFiller(int x, int y, int z)`  
  _public_
- **method** `int getFluidId(int x, int y, int z)`  
  _public_
- **method** `byte getFluidLevel(int x, int y, int z)`  
  _public_
- **method** `int getRotationIndex(int x, int y, int z)`  
  _public_
- **method** `BlockState getState(int x, int y, int z)`  
  _public_
- **method** `int getSupportValue(int x, int y, int z)`  
  _public_
- **method** `int getX()`  
  _public_
- **method** `int getZ()`  
  _public_
- **method** `boolean isTicking(int x, int y, int z)`  
  _public_
- **method** `boolean setBlock(int x, int y, int z, int id, BlockType blockType, int rotation, int filler, int settings)`  
  _public_
- **method** `void setState(int x, int y, int z, BlockState state, boolean notify)`  
  _public_
- **method** `boolean setTicking(int x, int y, int z, boolean ticking)`  
  _public_
- **method** `boolean testBlocks(int x, int y, int z, BlockType blockTypeToTest, int rotation, TriIntPredicate predicate)`  
  _public_
- **method** `boolean testBlockTypes(int x, int y, int z, BlockType blockTypeToTest, int rotation, IChunkAccessorSync.TestBlockFunction predicate)`  
  _public_
- **method** `boolean testPlaceBlock(int x, int y, int z, BlockType blockTypeToTest, int rotation)`  
  _public_
- **method** `boolean testPlaceBlock(int x, int y, int z, BlockType blockTypeToTest, int rotation, IChunkAccessorSync.TestBlockFunction filter)`  
  _public_
- **method** `new UnsupportedOperationException("Empty block accessor doesn't have a position!")`
- **method** `new UnsupportedOperationException("Empty block accessor doesn't have a position!")`
- **method** `new UnsupportedOperationException("Empty block accessor doesn't have a chunk accessor!")`

