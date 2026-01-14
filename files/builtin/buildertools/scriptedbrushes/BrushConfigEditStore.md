# builtin/buildertools/scriptedbrushes/BrushConfigEditStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/BrushConfigEditStore.java`

## Types

### class `BrushConfigEditStore`

```java
public class BrushConfigEditStore
```

#### Fields

- `BrushConfigChunkAccessor accessor`  
  _final_
- `BlockType> assetMap`
- `BlockSelection before`  
  _final_
- `int beforeFluid`
- `int block`
- `BlockMask blockMask`
- `BlockMask blockMask`
- `WorldChunk blocks`
- `BlockType blockType`
- `BrushConfig brushConfig`  
  _final_
- `WorldChunk chunk`
- `WorldChunk chunk`
- `int count`
- `BlockSelection current`  
  _private_
- `int currentBlock`
- `int currentBlock`
- `int currentBlock`
- `int currentFluid`
- `int currentFluid`
- `BuilderToolsPlugin.BuilderState.BlocksSampleData data`
- `return data`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `int halfHeight`
- `int halfWidth`
- `boolean hasHistory`
- `boolean hasHistory`
- `Int2IntOpenHashMap int2IntOpenHashMap`
- `int ix`
- `int iy`
- `int iz`
- `ObjectIterator<Int2IntMap.Entry> objectIterator`
- `Vector3i origin`
- `int originalFluidId`
- `byte originalFluidLevel`
- `LongOpenHashSet packedPlacedBlockPositions`  
  _final_
- `Int2IntMap.Entry pair`
- `BlockSelection previous`  
  _final_
- `int previousFluid`
- `return previousFluid`
- `boolean result`
- `return result`
- `int shapeHeight`
- `int shapeWidth`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `add(this.current)`
- **ctor** `addBlockAtWorldPos(x, y, z, blockId, 0, 0, 0)`
- **ctor** `addFluidAtWorldPos(x, y, z, originalFluidId, originalFluidLevel)`
- **ctor** `addFluidAtWorldPos(x, y, z, fluidId, fluidLevel)`
- **method** `new BlockSelection()`
- **method** `new BlockSelection(this.before)`
- **method** `new BlockSelection(this.before)`
- **method** `new BlockSelection()`
- **ctor** `BlocksSampleData()`
- **method** `public BrushConfigEditStore(LongOpenHashSet packedPlacedBlockPositions, @Nonnull BrushConfig brushConfig, World world)`
- **method** `void flushCurrentEditsToPrevious()`  
  _public_
- **ctor** `for(int ix = x - radius; ix <= x + radius; ix++)`
- **ctor** `for(int iz = z - radius; iz <= z + radius; iz++)`
- **ctor** `for(int iy = y - radius; iy <= y + radius; iy++)`
- **method** `BrushConfigChunkAccessor getAccessor()`  
  _public_
- **method** `BlockSelection getAfter()`  
  _public_
- **ctor** `getAsset(block)`
- **ctor** `getAssetMap()`
- **method** `BlockSelection getBefore()`  
  _public_
- **method** `int getBlock(int x, int y, int z)`  
  _public_
- **method** `return getBlock(x, y, z)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlock(ix, iy, iz)`
- **ctor** `getBlockAtWorldPos(x, y, z)`
- **ctor** `getBlockAtWorldPos(x, y, z)`
- **ctor** `getBlockIgnoringHistory(x, y, z)`
- **method** `int getBlockIncludingCurrent(int x, int y, int z)`  
  _public_
- **ctor** `getBlockMask()`
- **ctor** `getBlockMask()`
- **method** `BuilderToolsPlugin.BuilderState.BlocksSampleData getBlockSampledataIncludingPreviousStages(int x, int y, int z, int radius)`  
  _public_
- **ctor** `getFluid(x, y, z)`
- **ctor** `getFluid(x, y, z)`
- **method** `int getFluid(int x, int y, int z)`  
  _public_
- **ctor** `getFluidAtWorldPos(x, y, z)`
- **ctor** `getFluidAtWorldPos(x, y, z)`
- **ctor** `getFluidId(x, y, z)`
- **ctor** `getFluidId(x, y, z)`
- **ctor** `getFluidLevel(x, y, z)`
- **ctor** `getIntKey()`
- **ctor** `getIntValue()`
- **ctor** `getOrigin()`
- **method** `int getOriginalBlock(int x, int y, int z)`  
  _public_
- **method** `return getOriginalBlock(x, y, z)`
- **method** `int getOriginalFluid(int x, int y, int z)`  
  _private_
- **method** `return getOriginalFluid(x, y, z)`
- **ctor** `getShapeHeight()`
- **ctor** `getShapeWidth()`
- **ctor** `hasNext()`
- **ctor** `if(blocks != null)`
- **ctor** `if(beforeFluid < 0)`
- **ctor** `if(chunk != null)`
- **ctor** `if(chunk != null)`
- **ctor** `if(previousFluid >= 0)`
- **ctor** `if(count > data.mainBlockCount)`
- **ctor** `if(count > data.mainBlockNotAirCount && block != 0)`
- **method** `new Int2IntOpenHashMap()`
- **ctor** `iterator()`
- **ctor** `next()`
- **method** `boolean setBlock(int x, int y, int z, int blockId)`  
  _public_
- **method** `boolean setFluid(int x, int y, int z, int fluidId, byte fluidLevel)`  
  _private_
- **method** `boolean setMaterial(int x, int y, int z, @Nonnull Material material)`  
  _public_
- **ctor** `setPosition(origin.x, origin.y, origin.z)`

