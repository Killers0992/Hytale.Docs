# server/worldgen/chunk/ChunkGeneratorExecution.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/chunk/ChunkGeneratorExecution.java`

## Types

### class `ChunkGeneratorExecution`

```java
public class ChunkGeneratorExecution
```

#### Fields

- `GeneratedBlockChunk blockChunk`  
  _final_
- `BlockPriorityModifier blockPriorityModifier`  
  _private_
- `GeneratedBlockStateChunk blockStateChunk`  
  _final_
- `BlockType blockType`
- `BlockType blockType`
- `int c`
- `ChunkGenerator chunkGenerator`  
  _final_
- `int cx`
- `int cx`
- `int cz`
- `int cz`
- `int cz`
- `GeneratedEntityChunk entityChunk`  
  _final_
- `int envId`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `FluidSection fluidSection`
- `FluidSection fluidSection`
- `FluidSection fluidSection`
- `HeightThresholdInterpolator interpolator`  
  _final_
- `int ix`
- `int iz`
- `int m`
- `< m`
- `< m`
- `byte newFlags`
- `byte newFlags`
- `byte newPriority`
- `byte newPriority`
- `byte oldModified`
- `byte oldModified`
- `byte oldPriority`
- `byte oldPriority`
- `BlockPriorityChunk priorityChunk`  
  _final_
- `int r`
- `int radius`
- `int radius2`
- `int[] rawTint`
- `Holder<ChunkStore> section`
- `Holder<ChunkStore> section`
- `Holder<ChunkStore> section`
- `Holder<ChunkStore> section`
- `Holder<ChunkStore> section`
- `Holder<ChunkStore>[] sections`  
  _final_
- `long start`
- `long start`
- `WorldGenTimingsCollector timings`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public ChunkGeneratorExecution(int seed, @Nonnull ChunkGenerator chunkGenerator, GeneratedBlockChunk blockChunk, GeneratedBlockStateChunk blockStateChunk, GeneratedEntityChunk entityChunk, Holder<ChunkStore>[] sections)`
- **ctor** `clear(section, x, y, z)`
- **ctor** `clear(section, x, y, z)`
- **method** `void execute(int seed)`  
  _public_
- **ctor** `for(cx = -radius; cx < m; cx++)`
- **ctor** `for(int cz = -radius; cz < m; cz++)`
- **ctor** `for(cx = 0; cx < 32; cx++)`
- **ctor** `for(int cz = 0; cz < 32; cz++)`
- **ctor** `for(int ix = -radius; ix <= radius; ix++)`
- **ctor** `for(int iz = -radius; iz <= radius; iz++)`
- **ctor** `for(int cx = 0; cx < 32; cx++)`
- **ctor** `for(int cz = 0; cz < 32; cz++)`
- **ctor** `generateEnvironmentMapping(seed)`
- **method** `void generateEnvironmentMapping(int seed)`  
  _private_
- **ctor** `generateTintMapping(seed)`
- **method** `void generateTintMapping(int seed)`  
  _private_
- **ctor** `get(x, y, z)`
- **ctor** `get(x, y, z)`
- **ctor** `getAsset(block)`
- **ctor** `getAsset(block)`
- **method** `int getBlock(int x, int y, int z)`  
  _public_
- **ctor** `getBlock(x, y, z)`
- **method** `GeneratedBlockStateChunk getBlockStateChunk()`  
  _public_
- **method** `GeneratedBlockChunk getChunk()`  
  _public_
- **method** `ChunkGenerator getChunkGenerator()`  
  _public_
- **method** `CoreDataCacheEntry[] getCoreDataEntries()`  
  _public_
- **method** `GeneratedEntityChunk getEntityChunk()`  
  _public_
- **ctor** `getEntries()`
- **method** `int getFluid(int x, int y, int z)`  
  _public_
- **ctor** `getFluidId(x, y, z)`
- **method** `long getIndex()`  
  _public_
- **ctor** `getIndex()`
- **method** `HeightThresholdInterpolator getInterpolator()`  
  _public_
- **method** `BlockPriorityChunk getPriorityChunk()`  
  _public_
- **method** `int getRotationIndex(int x, int y, int z)`  
  _public_
- **ctor** `getRotationIndex(x, y, z)`
- **method** `Holder<ChunkStore> getSection(int y)`  
  _public_
- **ctor** `getTimings()`
- **method** `int getX()`  
  _public_
- **ctor** `getX()`
- **method** `int getZ()`  
  _public_
- **ctor** `getZ()`
- **method** `int globalX(int localX)`  
  _public_
- **method** `int globalZ(int localZ)`  
  _public_
- **ctor** `if(ix * ix + iz * iz <= radius2)`
- **ctor** `if(counter > 0)`
- **ctor** `if(type == -1)`
- **ctor** `if(newPriority >= oldModified)`
- **ctor** `if(supportValue >= 0)`
- **ctor** `if(type == -1)`
- **ctor** `if(newPriority >= oldModified)`
- **method** `int localX(int x)`  
  _protected_
- **method** `int localZ(int z)`  
  _protected_
- **ctor** `modifyCurrent(oldPriority, newPriority)`
- **ctor** `modifyCurrent(oldPriority, newPriority)`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **method** `void overrideBlock(int x, int y, int z, byte type, int block)`  
  _public_
- **ctor** `overrideBlock(x, y, z, type, block, null)`
- **method** `void overrideBlock(int x, int y, int z, byte type, int block, Holder<ChunkStore> holder)`  
  _public_
- **ctor** `overrideBlock(x, y, z, type, block, holder, 0, 0)`
- **method** `void overrideBlock(int x, int y, int z, byte type, BlockFluidEntry entry)`  
  _public_
- **method** `void overrideBlock(int x, int y, int z, byte type, int block, Holder<ChunkStore> holder, int rotation, int filler)`  
  _public_
- **method** `void overrideFluid(int x, int y, int z, byte type, int fluid)`  
  _public_
- **ctor** `populate(seed)`
- **ctor** `populate(seed, this)`
- **ctor** `populate(seed, this)`
- **ctor** `populate(seed, this)`
- **ctor** `populate(seed, this)`
- **ctor** `reset()`
- **ctor** `reset(section, x, y, z)`
- **ctor** `reset(section, x, y, z)`
- **ctor** `set(x, y, z, newPriority)`
- **ctor** `set(x, y, z, newPriority)`
- **ctor** `set(x, y, z, type)`
- **ctor** `set(x, y, z, type)`
- **method** `boolean setBlock(int x, int y, int z, byte type, int block)`  
  _public_
- **method** `boolean setBlock(int x, int y, int z, byte type, BlockFluidEntry entry)`  
  _public_
- **method** `boolean setBlock(int x, int y, int z, byte type, int block, int environment)`  
  _public_
- **method** `boolean setBlock(int x, int y, int z, byte type, BlockFluidEntry entry, int environment)`  
  _public_
- **method** `boolean setBlock(int x, int y, int z, byte type, int block, Holder<ChunkStore> holder)`  
  _public_
- **method** `return setBlock(x, y, z, type, block, holder, -1, 0, 0)`
- **method** `boolean setBlock(int x, int y, int z, byte type, int block, Holder<ChunkStore> holder, int supportValue, int rotation, int filler)`  
  _public_
- **ctor** `setBlock(x, y, z, block, rotation, filler)`
- **ctor** `setBlock(x, y, z, block, rotation, filler)`
- **method** `void setEnvironment(int x, int y, int z, int environment)`  
  _public_
- **ctor** `setEnvironment(x, y, z, environment)`
- **ctor** `setEnvironment(x, y, z, environment)`
- **ctor** `setEnvironment(x, y, z, environment)`
- **ctor** `setEnvironment(x, y, z, environment)`
- **ctor** `setEnvironmentColumn(cx, cz, envId)`
- **method** `boolean setFluid(int x, int y, int z, byte type, int fluid, int environment)`  
  _public_
- **method** `boolean setFluid(int x, int y, int z, byte type, int fluid)`  
  _public_
- **method** `boolean setFluid(int x, int y, int z, byte type, int fluid, byte fluidLevel)`  
  _public_
- **ctor** `setFluid(x, y, z, fluid, fluidLevel)`
- **method** `void setPriorityModifier(BlockPriorityModifier blockPriorityModifier)`  
  _public_
- **ctor** `setState(x, y, z, holder)`
- **ctor** `setState(x, y, z, holder)`
- **ctor** `setSupportValue(section, x, y, z, supportValue)`
- **ctor** `setTint(cx, cz, 0xFF000000 | r << 16 | g << 8 | b)`
- **ctor** `setTint(cx, cz, -65536)`
- **method** `int tintIndexLocal(int x, int z)`  
  _static_
- **method** `ZoneBiomeResult zoneBiomeResult(int cx, int cz)`  
  _public_
- **ctor** `zoneBiomeResult(cx, cz)`

