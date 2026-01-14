# builtin/fluid/FluidPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/fluid/FluidPlugin.java`

## Types

### class `FluidPlugin`

```java
public class FluidPlugin extends JavaPlugin
```

#### Fields

- `PreprocesorAccessor accessor`
- `Holder[] arrayOfHolder`
- `BlockChunk blockChunk`
- `BlockChunk blockChunk`  
  _final_
- `BlockType> blockMap`
- `BlockSection blockSection`
- `BlockSection blockSection`
- `BlockSection blockSection`  
  _public_
- `int blockX`
- `int blockY`
- `int blockZ`
- `boolean canSpread`
- `ChunkColumn column`
- `FluidSection fluid`
- `Fluid fluid`
- `int fluidId`
- `int fluidId`
- `Fluid> fluidMap`
- `FluidSection fluidSection`
- `FluidSection fluidSection2`
- `Fluid fluidType`
- `Holder<ChunkStore> holder`
- `int i`
- `int idx`
- `FluidPlugin instance`  
  _static_
- `return instance`
- `int j`
- `HytaleLogger LOGGER`  
  _final_
- `return null`
- `return null`
- `return null`
- `Holder<ChunkStore> section`
- `Holder<ChunkStore> section`
- `Holder<ChunkStore>[] sections`  
  _final_
- `long tick`  
  _public_
- `FluidTicker ticker`
- `int tickingBlocks`
- `WorldChunk wc`
- `WorldChunk worldChunk`  
  _final_
- `int y`
- `int z`

#### Methods / Constructors

- **method** `public FluidPlugin(@Nonnull JavaPluginInit init)`
- **ctor** `for(int i = 0; i < arrayOfHolder.length && /* 82 */ i < 10; i++)`
- **ctor** `for(int idx = 0; idx < 32768; idx++)`
- **ctor** `for(int j = 0; j < arrayOfHolder.length; j++)`
- **ctor** `forEnclosingClass()`
- **method** `FluidPlugin get()`  
  _static_
- **ctor** `getAsset(fluidId)`
- **ctor** `getAsset(fluidId)`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `BlockSection getBlockSection(int cx, int cy, int cz)`  
  _public_
- **ctor** `getChunk()`
- **ctor** `getFluidId(idx)`
- **ctor** `getFluidId(x, y, z)`
- **method** `FluidSection getFluidSection(int cx, int cy, int cz)`  
  _public_
- **ctor** `getHolder()`
- **ctor** `getSectionAtIndex(cy)`
- **ctor** `getSectionHolders()`
- **ctor** `getTicker()`
- **ctor** `getTickingBlocksCount()`
- **ctor** `getTickingBlocksCount()`
- **ctor** `if(fluidType == null)`
- **ctor** `if(y > 0)`
- **ctor** `if(j == 0)`
- **ctor** `if(fluidId == 0)`
- **ctor** `mergeTickingBlocks()`
- **method** `void onChunkPreProcess(@Nonnull ChunkPreLoadProcessEvent event)`  
  _static_
- **method** `public PreprocesorAccessor(WorldChunk worldChunk, BlockChunk blockChunk, Holder<ChunkStore>[] sections)`
- **ctor** `preTick(Instant.MIN)`
- **ctor** `registerGlobal(EventPriority.FIRST, ChunkPreLoadProcessEvent.class, FluidPlugin::onChunkPreProcess)`
- **method** `void setBlock(int x, int y, int z, int blockId)`  
  _public_
- **ctor** `setBlock(x, y, z, blockId, 157)`
- **ctor** `setTicking(idx, false)`
- **ctor** `setTicking(idx, true)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **ctor** `while(tickingBlocks != 0 && accessor.tick <= 100L)`
- **ctor** `xFromIndex(idx)`
- **ctor** `yFromIndex(idx)`
- **ctor** `zFromIndex(idx)`

### class `PreprocesorAccessor`

```java
static class PreprocesorAccessor implements FluidTicker.Accessor
```

#### Fields

- `BlockChunk blockChunk`  
  _final_
- `BlockSection blockSection`  
  _public_
- `return null`
- `return null`
- `return null`
- `Holder<ChunkStore>[] sections`  
  _final_
- `long tick`  
  _public_
- `WorldChunk worldChunk`  
  _final_

#### Methods / Constructors

- **method** `BlockSection getBlockSection(int cx, int cy, int cz)`  
  _public_
- **method** `FluidSection getFluidSection(int cx, int cy, int cz)`  
  _public_
- **ctor** `getSectionAtIndex(cy)`
- **method** `public PreprocesorAccessor(WorldChunk worldChunk, BlockChunk blockChunk, Holder<ChunkStore>[] sections)`
- **method** `void setBlock(int x, int y, int z, int blockId)`  
  _public_
- **ctor** `setBlock(x, y, z, blockId, 157)`

