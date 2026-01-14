# server/worldgen/chunk/populator/BlockPopulator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/chunk/populator/BlockPopulator.java`

## Types

### class `BlockPopulator`

```java
public class BlockPopulator
```

#### Fields

- `Biome biome`
- `int block`
- `BlockFluidEntry block`
- `NoiseBlockArray blockArray`
- `NoiseBlockArray.Entry[] blockEntries`
- `GeneratedBlockChunk chunk`
- `CoverContainer coverContainer`
- `CoverContainer.CoverContainerEntry.CoverContainerEntryPart coverEntry`
- `CoverContainer.CoverContainerEntry.CoverContainerEntryPart coverEntry`
- `int currentBlock`
- `int currentBlock`
- `int cx`
- `int cz`
- `boolean empty`
- `LayerContainer.DynamicLayerEntry entry`
- `LayerContainer.StaticLayerEntry entry`
- `int environmentId`
- `int environmentId`
- `return false`
- `return false`
- `FastRandom fastRandom`
- `BlockFluidEntry filling`
- `int fillingEnvironment`
- `int fluid`
- `double heightmapNoise`
- `int highest`
- `int i`
- `int i`
- `int i`
- `HeightThresholdInterpolator interpolator`
- `int j`
- `break label29`
- `BlockFluidEntry lastBlock`
- `LayerContainer layerContainer`
- `LayerContainer layers`
- `LayerContainer layers`
- `int layerY`
- `int max`
- `int maxY`
- `int min`
- `int min`
- `IBlockFluidCondition parentCondition`
- `int repetitions`
- `< repetitions`
- `int repetitions`
- `< repetitions`
- `int size`
- `< size`
- `< size`
- `IntList surfaceBlockList`
- `int surfaceY`
- `double threshold`
- `return true`
- `int x`
- `int y`
- `int y`
- `int y`
- `int y`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `add(y)`
- **ctor** `add(y)`
- **ctor** `clear()`
- **ctor** `eval(block, fluid)`
- **ctor** `eval(seed, x, z, y, random)`
- **ctor** `for(int cx = 0; cx < 32; cx++)`
- **ctor** `for(int cz = 0; cz < 32; cz++)`
- **ctor** `for(; y >= min; y--)`
- **ctor** `for(; y >= 0; y--)`
- **ctor** `for(int i = 0; i < size; i++)`
- **ctor** `for(int i = 0, size = surfaceBlockList.size()`
- **ctor** `for(int j = 0; j < repetitions;)`
- **ctor** `for(NoiseBlockArray.Entry blockEntry : blockEntries)`
- **ctor** `for(int i = 0; i < repetitions; i++)`
- **ctor** `for(int y = max - 1; y >= min; y--)`
- **method** `void generateBlockColumn(int seed, @Nonnull ChunkGeneratorExecution execution, int cx, int cz, @Nonnull Random random)`  
  _static_
- **ctor** `generateCovers(seed, execution, cx, cz, x, z, random, biome, surfaceBlockList)`
- **method** `void generateCovers(int seed, @Nonnull ChunkGeneratorExecution execution, int cx, int cz, int x, int z, @Nonnull Random random, @Nonnull Biome biome, @Nonnull IntList surfaceBlockList)`  
  _static_
- **ctor** `generateDynamicLayers(seed, execution, cx, cz, x, z, biome, surfaceBlockList)`
- **method** `void generateDynamicLayers(int seed, @Nonnull ChunkGeneratorExecution execution, int cx, int cz, int x, int z, @Nonnull Biome biome, @Nonnull IntList surfaceBlockList)`  
  _static_
- **ctor** `generateLayers(seed, execution, cx, cz, x, z, biome, surfaceBlockList)`
- **method** `void generateLayers(int seed, @Nonnull ChunkGeneratorExecution execution, int cx, int cz, int x, int z, @Nonnull Biome biome, @Nonnull IntList surfaceBlockList)`  
  _static_
- **ctor** `generateStaticLayers(seed, execution, cx, cz, x, z, biome)`
- **method** `void generateStaticLayers(int seed, @Nonnull ChunkGeneratorExecution execution, int cx, int cz, int x, int z, @Nonnull Biome biome)`  
  _static_
- **ctor** `get(random)`
- **ctor** `get(random)`
- **ctor** `getActiveEntry(seed, x, z)`
- **ctor** `getActiveEntry(seed, x, z)`
- **ctor** `getBiome()`
- **ctor** `getBlock(cx, y - 1, cz)`
- **ctor** `getBlock(cx, --layerY, cz)`
- **ctor** `getBlock(cx, --layerY, cz)`
- **ctor** `getBlockArray()`
- **ctor** `getBlockEntry()`
- **ctor** `getChunk()`
- **ctor** `getCoverContainer()`
- **ctor** `getEntries()`
- **ctor** `getEnvironmentId()`
- **ctor** `getEnvironmentId()`
- **ctor** `getFilling()`
- **ctor** `getFillingEnvironment()`
- **ctor** `getFluid(cx, y - 1, cz)`
- **ctor** `getHeightNoise(cx, cz)`
- **ctor** `getHeightThreshold(seed, x, z, y)`
- **ctor** `getHighestNonZero(cx, cz)`
- **ctor** `getInt(i)`
- **ctor** `getInterpolator()`
- **ctor** `getLayerContainer()`
- **ctor** `getLayerContainer()`
- **ctor** `getLayerContainer()`
- **ctor** `getLowestNonOne(cx, cz)`
- **ctor** `getMaxInt(seed, x, z)`
- **ctor** `getOffset(seed, x, z)`
- **ctor** `getParentCondition()`
- **ctor** `getRepetitions(seed, x, z)`
- **ctor** `getRepetitions(seed, x, z)`
- **ctor** `globalX(cx)`
- **ctor** `globalZ(cz)`
- **ctor** `if(threshold > heightmapNoise || threshold == 1.0D)`
- **ctor** `if(empty)`
- **ctor** `if(size == 0)`
- **ctor** `if(entry != null)`
- **ctor** `if(maxY > surfaceY)`
- **ctor** `if(entry != null)`
- **ctor** `if(repetitions > 0)`
- **ctor** `if(currentBlock != 0)`
- **ctor** `if(layerY <= min)`
- **ctor** `if(blockEntries.length == 0 && environmentId != Integer.MIN_VALUE)`
- **ctor** `if(currentBlock != 0)`
- **method** `boolean isMatchingCoverColumn(int seed, @Nonnull CoverContainer.CoverContainerEntry coverContainerEntry, @Nonnull Random random, int x, int z)`  
  _static_
- **method** `boolean isMatchingCoverHeight(int seed, @Nonnull CoverContainer.CoverContainerEntry coverContainerEntry, Random random, int x, int y, int z)`  
  _static_
- **method** `boolean isMatchingParentCover(@Nonnull ChunkGeneratorExecution execution, @Nonnull CoverContainer.CoverContainerEntry coverContainerEntry, int cx, int cz, int y, int defaultId, int defaultFluidId)`  
  _static_
- **ctor** `max(maxY, y)`
- **method** `void populate(int seed, @Nonnull ChunkGeneratorExecution execution)`  
  _static_
- **ctor** `putHeight(seed, x, z, highest)`
- **ctor** `set(i, maxY)`
- **ctor** `setEnvironment(cx, y, cz, environmentId)`
- **ctor** `size()`
- **ctor** `while(layerY > min)`

### class `LayerPopulator`

```java
static class LayerPopulator
```

#### Fields

- `BlockFluidEntry block`
- `NoiseBlockArray blockArray`
- `NoiseBlockArray.Entry[] blockEntries`
- `int currentBlock`
- `int currentBlock`
- `LayerContainer.DynamicLayerEntry entry`
- `LayerContainer.StaticLayerEntry entry`
- `int environmentId`
- `int environmentId`
- `int i`
- `int i`
- `int j`
- `break label29`
- `BlockFluidEntry lastBlock`
- `LayerContainer layers`
- `LayerContainer layers`
- `int layerY`
- `int max`
- `int maxY`
- `int min`
- `int repetitions`
- `< repetitions`
- `int repetitions`
- `< repetitions`
- `< size`
- `int surfaceY`
- `int y`
- `int y`

#### Methods / Constructors

- **ctor** `for(int i = 0, size = surfaceBlockList.size()`
- **ctor** `for(int j = 0; j < repetitions;)`
- **ctor** `for(NoiseBlockArray.Entry blockEntry : blockEntries)`
- **ctor** `for(int i = 0; i < repetitions; i++)`
- **ctor** `for(int y = max - 1; y >= min; y--)`
- **ctor** `generateDynamicLayers(seed, execution, cx, cz, x, z, biome, surfaceBlockList)`
- **method** `void generateDynamicLayers(int seed, @Nonnull ChunkGeneratorExecution execution, int cx, int cz, int x, int z, @Nonnull Biome biome, @Nonnull IntList surfaceBlockList)`  
  _static_
- **method** `void generateLayers(int seed, @Nonnull ChunkGeneratorExecution execution, int cx, int cz, int x, int z, @Nonnull Biome biome, @Nonnull IntList surfaceBlockList)`  
  _static_
- **ctor** `generateStaticLayers(seed, execution, cx, cz, x, z, biome)`
- **method** `void generateStaticLayers(int seed, @Nonnull ChunkGeneratorExecution execution, int cx, int cz, int x, int z, @Nonnull Biome biome)`  
  _static_
- **ctor** `getActiveEntry(seed, x, z)`
- **ctor** `getActiveEntry(seed, x, z)`
- **ctor** `getBlock(cx, --layerY, cz)`
- **ctor** `getBlock(cx, --layerY, cz)`
- **ctor** `getBlockArray()`
- **ctor** `getBlockEntry()`
- **ctor** `getEntries()`
- **ctor** `getEnvironmentId()`
- **ctor** `getEnvironmentId()`
- **ctor** `getInt(i)`
- **ctor** `getLayerContainer()`
- **ctor** `getLayerContainer()`
- **ctor** `getMaxInt(seed, x, z)`
- **ctor** `getOffset(seed, x, z)`
- **ctor** `getRepetitions(seed, x, z)`
- **ctor** `getRepetitions(seed, x, z)`
- **ctor** `if(entry != null)`
- **ctor** `if(maxY > surfaceY)`
- **ctor** `if(entry != null)`
- **ctor** `if(repetitions > 0)`
- **ctor** `if(currentBlock != 0)`
- **ctor** `if(layerY <= min)`
- **ctor** `if(blockEntries.length == 0 && environmentId != Integer.MIN_VALUE)`
- **ctor** `if(currentBlock != 0)`
- **ctor** `max(maxY, y)`
- **ctor** `set(i, maxY)`
- **ctor** `setEnvironment(cx, y, cz, environmentId)`
- **ctor** `while(layerY > min)`

