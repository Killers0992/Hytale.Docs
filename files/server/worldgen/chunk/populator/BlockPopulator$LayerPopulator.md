# server/worldgen/chunk/populator/BlockPopulator$LayerPopulator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/chunk/populator/BlockPopulator$LayerPopulator.java`

## Types

### class `LayerPopulator`

```java
class LayerPopulator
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

