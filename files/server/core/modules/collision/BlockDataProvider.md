# server/core/modules/collision/BlockDataProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/BlockDataProvider.java`

## Types

### class `BlockDataProvider`

```java
public class BlockDataProvider extends BlockData /* */
```

#### Fields

- `WorldChunk chunk`  
  _protected_
- `BlockSection chunkSection`  
  _protected_
- `int chunkSectionIndex`  
  _protected_
- `Ref<ChunkStore> chunkSectionRef`  
  _protected_
- `int chunkX`  
  _protected_
- `int chunkX`
- `int chunkX`
- `int chunkX`
- `int chunkX`
- `int chunkX`
- `int chunkY`  
  _protected_
- `int chunkY`
- `int chunkY`
- `int chunkZ`  
  _protected_
- `int chunkZ`
- `int chunkZ`
- `int chunkZ`
- `int chunkZ`
- `int chunkZ`
- `Fluid fluid`
- `int fluidId`
- `byte fluidLevel`
- `FluidSection fluidSection`
- `FluidSection fluidSection`
- `int FULL_LEVEL`  
  _static_
- `int INVALID_CHUNK_SECTION_INDEX`  
  _final_
- `int newBlockId`
- `int sectionIndex`
- `int sectionIndex`
- `int sectionIndex`
- `World world`  
  _protected_

#### Methods / Constructors

- **ctor** `chunkCoordinate(x)`
- **ctor** `chunkCoordinate(z)`
- **ctor** `chunkCoordinate(x)`
- **ctor** `chunkCoordinate(z)`
- **ctor** `chunkCoordinate(x)`
- **ctor** `chunkCoordinate(z)`
- **ctor** `chunkCoordinate(x)`
- **ctor** `chunkCoordinate(y)`
- **ctor** `chunkCoordinate(z)`
- **ctor** `chunkCoordinate(x)`
- **ctor** `chunkCoordinate(y)`
- **ctor** `chunkCoordinate(z)`
- **method** `void cleanup()`  
  _public_
- **ctor** `cleanup0()`
- **ctor** `cleanup0()`
- **method** `void cleanup0()`  
  _protected_
- **ctor** `get(x, y, z)`
- **ctor** `getAsset(newBlockId)`
- **ctor** `getAsset(fluidId)`
- **ctor** `getChunkSectionReference(chunkX, chunkY, chunkZ)`
- **ctor** `getChunkSectionReference(chunkX, chunkY, chunkZ)`
- **ctor** `getFiller(x, y, z)`
- **ctor** `getFluidId(x, y, z)`
- **ctor** `getFluidLevel(x, y, z)`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getRotationIndex(x, y, z)`
- **ctor** `if(newBlockId == 0 && fluidId == 0)`
- **ctor** `if(newBlockId == 1)`
- **ctor** `if(this.chunkSection == null || this.chunkSectionIndex != sectionIndex)`
- **ctor** `if(this.chunkSection == null || this.chunkSectionIndex != sectionIndex)`
- **ctor** `if(this.chunkSection == null || this.chunkSectionIndex != sectionIndex)`
- **ctor** `indexSection(y)`
- **ctor** `indexSection(y)`
- **ctor** `indexSection(y)`
- **method** `void initialize(World world)`  
  _public_
- **ctor** `materialFromFillLevel(fluid, fluidLevel)`
- **ctor** `materialFromFillLevel(fluid, fluidLevel)`
- **method** `int materialFromFillLevel(@Nonnull Fluid fluid, byte level)`  
  _static_
- **method** `void read(int x, int y, int z)`  
  _public_
- **ctor** `readBlockId(x, y, z)`
- **method** `int readBlockId(int x, int y, int z)`  
  _protected_
- **ctor** `readFiller(x, y, z)`
- **method** `int readFiller(int x, int y, int z)`  
  _protected_
- **ctor** `readFluidId(x, y, z)`
- **method** `int readFluidId(int x, int y, int z)`  
  _protected_
- **ctor** `readFluidLevel(x, y, z)`
- **method** `byte readFluidLevel(int x, int y, int z)`  
  _protected_
- **ctor** `readRotation(x, y, z)`
- **method** `int readRotation(int x, int y, int z)`  
  _protected_
- **ctor** `setBlock(0, BlockType.EMPTY, 0, 1)`
- **ctor** `setBlock(1, BlockType.UNKNOWN, 0, 4)`
- **ctor** `setBlock(newBlockId, this.blockType, 0, 4)`
- **method** `void setBlock(int id, @Nonnull BlockType type, int rotation, int material, BlockBoundingBoxes box)`  
  _protected_
- **method** `void setBlock(int id, @Nonnull BlockType type, int rotation, int material)`  
  _protected_
- **ctor** `setBlock(id, type, rotation, material, BlockBoundingBoxes.UNIT_BOX)`

