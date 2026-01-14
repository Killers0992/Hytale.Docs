# server/worldgen/chunk/ChunkGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/chunk/ChunkGenerator.java`

## Types

### class `ChunkGenerator`

```java
public class ChunkGenerator implements IBenchmarkableWorldGen, ValidatableWorldGen, MetricProvider, IWorldMapProvider
```

#### Fields

- `Transform[] array`
- `return array`
- `Holder[] arrayOfHolder`
- `double avg`
- `ChunkWorldgenBenchmark benchmark`  
  _final_
- `Biome biome`
- `InterpolatedBiomeCountList biomeCounts`
- `InterpolatedBiomeCountList biomeCounts`
- `ZoneBiomeResult biomeResult`
- `IntList biomes`
- `IntList biomes`
- `IntList biomes`
- `IntList biomes`
- `GeneratedBlockChunk blockChunk`
- `GeneratedBlockStateChunk blockStateChunk`
- `CaveGenerator caveGenerator`
- `CaveGeneratorCache caveGeneratorCache`  
  _final_
- `ZoneBiomeResult center`
- `int counter`
- `int counter`
- `Path dataFolder`  
  _final_
- `int distance2`
- `long end`
- `GeneratedEntityChunk entityChunk`
- `ArrayList<UniquePrefabContainer.UniquePrefabEntry> entries`
- `CoreDataCacheEntry entry`
- `CoreDataCacheEntry entry`
- `ThreadPoolExecutor executor`  
  _final_
- `double factor`
- `FadeContainer fadeContainer`
- `GeneratedChunk generatedChunk`
- `return generatedChunk`
- `Supplier<GeneratedChunk> generatedChunkSupplier`  
  _final_
- `ChunkGeneratorCache generatorCache`  
  _final_
- `int height`
- `double heightmapNoise`
- `double heightNoise`
- `double heightNoise`
- `double heightThresholdContext`
- `int highestNonZero`
- `return highestNonZero`
- `int i`
- `int i`
- `int i`
- `int i`
- `int id`
- `int id`
- `int ix`
- `int iz`
- `ArrayList<Transform> list`
- `int lowestNonOne`
- `return lowestNonOne`
- `double n`
- `return n`
- `return null`
- `return null`
- `int POOL_SIZE`  
  _final_
- `Vector3i position`
- `Vector2i position`
- `PrefabLoadingCache prefabLoadingCache`  
  _final_
- `InterpolatedBiomeCountList.BiomeCountResult r`
- `InterpolatedBiomeCountList.BiomeCountResult r`
- `int radius`
- `int radius2`
- `Random random`
- `return result`
- `InterpolatedBiomeCountList.BiomeCountResult result`
- `< size`
- `< size`
- `< size`
- `< size`
- `Vector3d spawnPosition`
- `Vector3f spawnRotation`
- `long start`
- `ZoneGeneratorResult tempZoneResult`
- `ThreadLocal<ChunkGeneratorResource> THREAD_LOCAL`  
  _final_
- `float threshold`
- `float threshold`
- `float threshold`
- `double time`
- `long time`
- `WorldGenTimingsCollector timings`  
  _final_
- `int TINT_INTERPOLATION_RADIUS`  
  _final_
- `UniquePrefabCache uniquePrefabCache`  
  _final_
- `int v`
- `int v`
- `BitSet visited`
- `int y`
- `return y`
- `int y`
- `return y`
- `ZoneBiomeResult zoneBiomeResult`
- `UniquePrefabContainer.UniquePrefabEntry[] zoneEntries`
- `UniquePrefabContainer.UniquePrefabEntry[] zoneEntries`
- `ZonePatternGenerator zonePatternGenerator`
- `ZonePatternGenerator zonePatternGenerator`
- `ZonePatternGeneratorCache zonePatternGeneratorCache`  
  _final_
- `ZonePatternProvider zonePatternProvider`  
  _final_
- `ZoneGeneratorResult zoneResult`

#### Methods / Constructors

- **ctor** `add(biomeResult, distance2)`
- **ctor** `allowCoreThreadTimeOut(true)`
- **ctor** `caveGenerator()`
- **method** `new CaveGeneratorCache(this::generateCave, 5000, 30L)`
- **method** `public ChunkGenerator(ZonePatternProvider zonePatternProvider, Path dataFolder)`
- **method** `new ChunkGeneratorCache(this::generateZoneBiomeResultAt, this::generateInterpolatedBiomeCountAt, this::generateHeight, this::generateInterpolatedHeightNoise, 50000, 20L)`
- **method** `new ChunkWorldgenBenchmark()`
- **ctor** `clear()`
- **ctor** `ensureHeightNoise(seed, x, z, entry)`
- **ctor** `ensureHeightNoise(seed, x, z, entry)`
- **ctor** `exceptionally(t -> { /* */ throw new SkipSentryException(t)`
- **ctor** `execute(seed)`
- **ctor** `for(int ix = -radius; ix <= radius; ix++)`
- **ctor** `for(int iz = -radius; iz <= radius; iz++)`
- **ctor** `for(int i = 0, size = biomes.size()`
- **ctor** `for(int i = 0, size = biomes.size()`
- **ctor** `for(int i = 0, size = biomes.size()`
- **ctor** `for(int i = 0, size = biomes.size()`
- **ctor** `for(int y = generateHighestThresholdDependent(biomeCounts)`
- **ctor** `for(int y = generateHighestThresholdDependent(biomeCounts)`
- **method** `CompletableFuture<GeneratedChunk> generate(int seed, long index, int x, int z, @Nullable LongPredicate stillNeeded)`  
  _public_
- **ctor** `generate(seed, this, caveType, x, height, z)`
- **ctor** `generate(seed, position, this)`
- **ctor** `generateBiomeAt(zoneResult, seed, x, z)`
- **method** `Cave generateCave(@Nonnull CaveType caveType, int seed, int x, int z)`  
  _public_
- **method** `int generateHeight(int seed, int x, int z)`  
  _public_
- **method** `int generateHeightBetween(int seed, int x, int z, @Nonnull IHeightThresholdInterpreter interpreter)`  
  _public_
- **method** `int generateHighestThresholdDependent(@Nonnull InterpolatedBiomeCountList biomeCounts)`  
  _public_
- **method** `void generateInterpolatedBiomeCountAt(int seed, int x, int z, @Nonnull InterpolatedBiomeCountList biomeCountList)`  
  _public_
- **method** `double generateInterpolatedHeightNoise(@Nonnull InterpolatedBiomeCountList biomeCounts)`  
  _public_
- **method** `float generateInterpolatedThreshold(int seed, int x, int z, int y, @Nonnull InterpolatedBiomeCountList biomeCounts)`  
  _static_
- **ctor** `generateInterpolatedThreshold(seed, x, z, y, biomeCounts)`
- **ctor** `generateInterpolatedThreshold(seed, x, z, y, biomeCounts)`
- **method** `int generateLowestThresholdDependent(@Nonnull InterpolatedBiomeCountList biomeCounts)`  
  _public_
- **method** `UniquePrefabContainer.UniquePrefabEntry[] generateUniquePrefabs(int seed)`  
  _public_
- **method** `ZoneBiomeResult generateZoneBiomeResultAt(int seed, int x, int z)`  
  _public_
- **method** `ZoneBiomeResult generateZoneBiomeResultAt(int seed, int x, int z, @Nonnull ZoneBiomeResult result)`  
  _public_
- **method** `new GeneratorChunkWorldMap(this, this.executor)`
- **ctor** `get(seed, x, z)`
- **ctor** `get(seed)`
- **ctor** `get(caveType, seed, x, z)`
- **ctor** `get(seed)`
- **ctor** `get()`
- **ctor** `get(seed, x, z)`
- **ctor** `get()`
- **method** `ChunkWorldgenBenchmark getBenchmark()`  
  _public_
- **ctor** `getBiomeCountResult(seed, x, z)`
- **ctor** `getBiomeIds()`
- **ctor** `getBiomeIds()`
- **ctor** `getBiomeIds()`
- **ctor** `getBiomeIds()`
- **ctor** `getBlockChunk()`
- **ctor** `getBlockStateChunk()`
- **method** `Cave getCave(@Nonnull CaveType caveType, int seed, int x, int z)`  
  _public_
- **ctor** `getContext(seed, x, z)`
- **method** `CoreDataCacheEntry getCoreData(int seed, int x, int z)`  
  _public_
- **ctor** `getCoreData(seed, x, z)`
- **ctor** `getCoreData(seed, x, z)`
- **method** `Path getDataFolder()`  
  _public_
- **ctor** `getEntityChunk()`
- **ctor** `getFadeContainer()`
- **method** `IWorldMap getGenerator(World world)`  
  _public_
- **method** `int getHeight(int seed, int x, int z)`  
  _public_
- **ctor** `getHeight(seed, x, z)`
- **ctor** `getHeight(seed, x, z)`
- **ctor** `getHighestNonZero()`
- **ctor** `getInt(i)`
- **ctor** `getInt(i)`
- **method** `InterpolatedBiomeCountList getInterpolatedBiomeCountAt(int seed, int x, int z)`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **method** `PrefabLoadingCache getPrefabLoadingCache()`  
  _public_
- **ctor** `getRadius()`
- **method** `ChunkGeneratorResource getResource()`  
  _static_
- **ctor** `getSections()`
- **method** `Transform[] getSpawnPoints(int seed)`  
  _public_
- **ctor** `getTerrainFactor(zoneResult)`
- **method** `WorldGenTimingsCollector getTimings()`  
  _public_
- **method** `UniquePrefabContainer.UniquePrefabEntry[] getUniquePrefabs(int seed)`  
  _public_
- **ctor** `getZoneBiomeResult(seed, x, z)`
- **method** `ZoneBiomeResult getZoneBiomeResultAt(int seed, int x, int z)`  
  _public_
- **ctor** `getZoneBiomeResultAt(seed, x, z)`
- **ctor** `getZoneBiomeResultAt(seed, x + ix, z + iz)`
- **ctor** `getZoneBiomeResultAt(seed, x, z)`
- **method** `ZonePatternGenerator getZonePatternGenerator(int seed)`  
  _public_
- **ctor** `getZonePatternGenerator(seed)`
- **ctor** `getZonePatternGenerator(seed)`
- **method** `ZonePatternProvider getZonePatternProvider()`  
  _public_
- **ctor** `getZoneResult()`
- **ctor** `if(ix != 0 || iz != 0)`
- **ctor** `if(distance2 <= radius2)`
- **ctor** `if(threshold > heightNoise || threshold == 1.0D)`
- **ctor** `isInvalid(this.zonePatternProvider, this.executor)`
- **ctor** `join()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **method** `void onExecutorShutdown()`  
  _final_
- **method** `new PrefabLoadingCache()`
- **method** `void putHeight(int seed, int x, int z, int y)`  
  _public_
- **ctor** `putHeight(seed, x, z, y)`
- **ctor** `reportChunk(end + start)`
- **ctor** `rotate(spawnPosition)`
- **ctor** `setBiome(biome)`
- **ctor** `setCenter(center)`
- **ctor** `setCoordinates(index, x, z)`
- **ctor** `setHeightmapNoise(heightmapNoise)`
- **ctor** `setHeightThresholdContext(heightThresholdContext)`
- **ctor** `setSeed(seed * 1494360372L)`
- **ctor** `setZoneResult(zoneResult)`
- **method** `void shutdown()`  
  _public_
- **ctor** `shutdown()`
- **ctor** `toArray(x$0 -> new UniquePrefabContainer.UniquePrefabEntry[x$0])`
- **method** `MetricResults toMetricResults()`  
  _public_
- **ctor** `toMetricResults(this.timings)`
- **method** `String toString(boolean timings, boolean zonePatternGenerator)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `return toString(true, true)`
- **method** `new UniquePrefabCache(this::generateUniquePrefabs, 50, 300L)`
- **method** `boolean validate()`  
  _public_
- **method** `new Vector3f(Vector3f.ZERO)`
- **ctor** `withInitial(ChunkGeneratorResource::new)`
- **method** `new WorldGenTimingsCollector(this.executor)`
- **method** `new ZonePatternGeneratorCache(zonePatternProvider)`

