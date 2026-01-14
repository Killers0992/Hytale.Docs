# math/util/ChunkUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/util/ChunkUtil.java`

## Types

### class `ChunkUtil`

```java
public class ChunkUtil
```

#### Fields

- `int BITS`  
  _final_
- `int BITS2`  
  _final_
- `ByteBuffer byteBuffer`
- `ByteBuffer byteBuffer`
- `int HEIGHT`  
  _final_
- `int HEIGHT_MASK`  
  _final_
- `int HEIGHT_MINUS_1`  
  _final_
- `int HEIGHT_SECTIONS`  
  _final_
- `int MIN_ENTITY_Y`  
  _final_
- `int MIN_SECTION`  
  _final_
- `int MIN_Y`  
  _final_
- `int NON_CHUNK_MASK`  
  _final_
- `long NOT_FOUND`  
  _final_
- `int SIZE`  
  _final_
- `int SIZE_2`  
  _final_
- `int SIZE_BLOCKS`  
  _final_
- `int SIZE_BLOCKS_COLUMN`  
  _final_
- `int SIZE_COLUMNS`  
  _final_
- `int SIZE_COLUMNS_MASK`  
  _final_
- `int SIZE_MASK`  
  _final_
- `int SIZE_MINUS_1`  
  _final_

#### Methods / Constructors

- **ctor** `array()`
- **ctor** `array()`
- **method** `int chunkCoordinate(double block)`  
  _static_
- **method** `int chunkCoordinate(int block)`  
  _static_
- **method** `int chunkCoordinate(long block)`  
  _static_
- **method** `int indexBlock(int x, int y, int z)`  
  _static_
- **method** `int indexBlockFromColumn(int column, int y)`  
  _static_
- **method** `int indexBlockInColumn(int x, int y, int z)`  
  _static_
- **method** `int indexBlockInColumnFromColumn(int column, int y)`  
  _static_
- **ctor** `indexChunk(-2147483648, -2147483648)`
- **method** `long indexChunk(int x, int z)`  
  _static_
- **method** `long indexChunkFromBlock(int blockX, int blockZ)`  
  _static_
- **method** `long indexChunkFromBlock(double blockX, double blockZ)`  
  _static_
- **method** `int indexColumn(int x, int z)`  
  _static_
- **method** `int indexSection(int y)`  
  _static_
- **method** `byte[] intToByteArray(@Nonnull int[] data)`  
  _static_
- **method** `boolean isBorderBlock(int x, int z)`  
  _static_
- **method** `return isBorderBlock(x, z)`
- **method** `boolean isBorderBlockGlobal(int x, int z)`  
  _static_
- **method** `boolean isInsideChunk(int chunkX, int chunkZ, int x, int z)`  
  _static_
- **method** `boolean isInsideChunkRelative(int x, int z)`  
  _static_
- **method** `boolean isSameChunk(int x0, int z0, int x1, int z1)`  
  _static_
- **method** `boolean isSameChunkSection(int x0, int y0, int z0, int x1, int y1, int z1)`  
  _static_
- **method** `boolean isWithinLocalChunk(int x, int z)`  
  _static_
- **method** `int localCoordinate(long v)`  
  _static_
- **method** `int maxBlock(int index)`  
  _static_
- **method** `int minBlock(int index)`  
  _static_
- **ctor** `order(ByteOrder.LITTLE_ENDIAN)`
- **ctor** `order(ByteOrder.LITTLE_ENDIAN)`
- **ctor** `put(data)`
- **ctor** `put(data)`
- **ctor** `return(x >= 0 && z >= 0 && x < 32 && z < 32)`
- **ctor** `return(x == 0 || z == 0 || x == 31 || z == 31)`
- **method** `byte[] shortToByteArray(@Nonnull short[] data)`  
  _static_
- **method** `int worldCoordFromLocalCoord(int chunkCoord, int localCoord)`  
  _static_
- **method** `int xFromBlockInColumn(int index)`  
  _static_
- **method** `int xFromColumn(int index)`  
  _static_
- **method** `int xFromIndex(int index)`  
  _static_
- **method** `int xOfChunkIndex(long index)`  
  _static_
- **method** `int yFromBlockInColumn(int index)`  
  _static_
- **method** `int yFromIndex(int index)`  
  _static_
- **method** `int zFromBlockInColumn(int index)`  
  _static_
- **method** `int zFromColumn(int index)`  
  _static_
- **method** `int zFromIndex(int index)`  
  _static_
- **method** `int zOfChunkIndex(long index)`  
  _static_

