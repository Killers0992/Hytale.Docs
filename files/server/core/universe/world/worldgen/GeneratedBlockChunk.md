# server/core/universe/world/worldgen/GeneratedBlockChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldgen/GeneratedBlockChunk.java`

## Types

### class `GeneratedBlockChunk`

```java
public class GeneratedBlockChunk
```

#### Fields

- `int blockId`
- `GeneratedChunkSection chunkSection`
- `GeneratedChunkSection[] chunkSections`  
  _final_
- `EnvironmentChunk environments`  
  _final_
- `ShortBytePalette height`
- `return height`
- `ShortBytePalette height`
- `long index`  
  _protected_
- `int index`
- `int index`
- `HytaleLogger LOGGER`  
  _final_
- `return null`
- `GeneratedChunkSection section`
- `GeneratedChunkSection section`
- `GeneratedChunkSection section`
- `GeneratedChunkSection section`
- `int sectionIndex`
- `IntBytePalette tint`  
  _final_
- `BlockType type`
- `int x`  
  _protected_
- `int x`
- `int y`
- `return y`
- `int y`
- `int z`  
  _protected_
- `int z`

#### Methods / Constructors

- **method** `new BlockChunk(this.x, this.z, height, this.tint, this.environments)`
- **ctor** `for(int x = 0; x < 32; x++)`
- **ctor** `for(int z = 0; z < 32; z++)`
- **ctor** `for(int y = 0; y < this.chunkSections.length; y++)`
- **ctor** `forEnclosingClass()`
- **method** `public GeneratedBlockChunk()`
- **method** `public GeneratedBlockChunk(long index, int x, int z)`
- **method** `public GeneratedBlockChunk(long index, int x, int z, IntBytePalette tint, EnvironmentChunk environments, GeneratedChunkSection[] chunkSections)`
- **method** `new GeneratedChunkSection()`
- **method** `new GeneratedChunkSection()`
- **method** `ShortBytePalette generateHeight()`  
  _public_
- **ctor** `generateHeight()`
- **ctor** `get(x, z)`
- **ctor** `get(x, y, z)`
- **ctor** `getAsset(blockId)`
- **ctor** `getBlock(x, y, z)`
- **method** `int getBlock(int x, int y, int z)`  
  _public_
- **ctor** `getBlock(x, y, z)`
- **method** `int getEnvironment(int x, int y, int z)`  
  _public_
- **method** `int getHeight(int x, int z)`  
  _public_
- **method** `long getIndex()`  
  _public_
- **method** `int getRotationIndex(int x, int y, int z)`  
  _public_
- **ctor** `getRotationIndex(x, y, z)`
- **ctor** `getSection(y)`
- **method** `GeneratedChunkSection getSection(int y)`  
  _public_
- **ctor** `getSection(y)`
- **ctor** `getSection(y)`
- **ctor** `getSection(y)`
- **method** `int getTint(int x, int z)`  
  _public_
- **method** `int getX()`  
  _public_
- **method** `int getZ()`  
  _public_
- **ctor** `if(section == null)`
- **ctor** `if(index >= 0 && index < this.chunkSections.length)`
- **ctor** `if(section == null)`
- **ctor** `if(section == null)`
- **ctor** `if(y < 0 || y >= 320)`
- **ctor** `if(section == null)`
- **ctor** `if(blockId == 0)`
- **ctor** `if(index >= 0 && index < this.chunkSections.length)`
- **ctor** `if(chunkSection != null)`
- **ctor** `indexSection(y)`
- **ctor** `indexSection(y)`
- **ctor** `indexSection(y)`
- **ctor** `initialize(sectionIndex)`
- **method** `GeneratedChunkSection initialize(int section)`  
  _private_
- **method** `void removeSection(int y)`  
  _public_
- **ctor** `set(x, z, tint)`
- **ctor** `set(x, y, z, environment)`
- **method** `void setBlock(int x, int y, int z, int blockId, int rotation, int filler)`  
  _public_
- **ctor** `setBlock(x, y, z, blockId, rotation, filler)`
- **ctor** `setColumn(x, z, environment)`
- **method** `void setCoordinates(long index, int x, int z)`  
  _public_
- **method** `void setEnvironment(int x, int y, int z, int environment)`  
  _public_
- **method** `void setEnvironmentColumn(int x, int z, int environment)`  
  _public_
- **method** `void setTint(int x, int z, int tint)`  
  _public_
- **method** `new ShortBytePalette()`
- **ctor** `this(0L, 0, 0)`
- **method** `BlockChunk toBlockChunk(Holder<ChunkStore>[] sectionHolders)`  
  _public_
- **ctor** `trim()`
- **ctor** `while(--y > 0)`

