# builtin/buildertools/EditOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/EditOperation.java`

## Types

### class `EditOperation`

```java
public class EditOperation
```

#### Fields

- `OverridableChunkAccessor accessor`  
  _final_
- `BlockSelection after`  
  _final_
- `BlockSelection before`  
  _final_
- `int beforeFluid`
- `BlockMask blockMask`  
  _final_
- `BlockAccessor blocks`
- `BlockAccessor chunk`
- `BlockAccessor chunk`
- `int currentBlock`
- `int currentBlock`
- `int currentFluid`
- `int currentFluid`
- `return false`
- `return false`
- `return false`
- `return false`
- `Vector3i max`  
  _final_
- `Vector3i min`  
  _final_
- `int originalFluidId`
- `byte originalFluidLevel`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `addBlockAtWorldPos(x, y, z, blockId, rotation, 0, 0)`
- **ctor** `addFluidAtWorldPos(x, y, z, originalFluidId, originalFluidLevel)`
- **ctor** `addFluidAtWorldPos(x, y, z, fluidId, fluidLevel)`
- **method** `new BlockSelection()`
- **method** `new BlockSelection(this.before)`
- **method** `public EditOperation(@Nonnull World world, int x, int y, int z, int editRange, Vector3i min, Vector3i max, BlockMask blockMask)`
- **method** `OverridableChunkAccessor getAccessor()`  
  _public_
- **method** `BlockSelection getAfter()`  
  _public_
- **method** `BlockSelection getBefore()`  
  _public_
- **method** `int getBlock(int x, int y, int z)`  
  _public_
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlock(x, y, z)`
- **method** `BlockMask getBlockMask()`  
  _public_
- **ctor** `getFluid(x, y, z)`
- **ctor** `getFluid(x, y, z)`
- **method** `int getFluid(int x, int y, int z)`  
  _public_
- **ctor** `getFluidAtWorldPos(x, y, z)`
- **ctor** `getFluidId(x, y, z)`
- **ctor** `getFluidId(x, y, z)`
- **ctor** `getFluidLevel(x, y, z)`
- **ctor** `if(min != null && max != null)`
- **ctor** `if(blockId == 0)`
- **ctor** `if(beforeFluid < 0)`
- **ctor** `if(chunk != null)`
- **method** `boolean setBlock(int x, int y, int z, int blockId)`  
  _public_
- **method** `return setBlock(x, y, z, blockId, 0)`
- **method** `boolean setBlock(int x, int y, int z, int blockId, int rotation)`  
  _public_
- **method** `boolean setFluid(int x, int y, int z, int fluidId, byte fluidLevel)`  
  _private_
- **method** `boolean setMaterial(int x, int y, int z, @Nonnull Material material)`  
  _public_
- **ctor** `setPosition(x, y, z)`
- **ctor** `setSelectionArea(min, max)`

