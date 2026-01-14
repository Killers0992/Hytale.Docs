# server/worldgen/prefab/unique/UniquePrefabGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/prefab/unique/UniquePrefabGenerator.java`

## Types

### class `UniquePrefabGenerator`

```java
public class UniquePrefabGenerator
```

#### Fields

- `float angle`
- `BlockFluidEntry block`
- `PrefabCategory category`  
  _final_
- `UniquePrefabConfiguration configuration`  
  _final_
- `CoverContainer.CoverContainerEntry[] coverContainerEntries`
- `double d1`
- `double distance`
- `double dx`
- `int dx`
- `double dz`
- `int dz`
- `int failed`
- `return false`
- `BlockFluidEntry groundCover`
- `int height`
- `int height`
- `int height`
- `ICoordinateRndCondition heightCondition`
- `int i`
- `int lx`
- `int lx`
- `int lz`
- `int lz`
- `MaskProvider maskProvider`
- `String name`  
  _final_
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `CoverContainer.CoverContainerEntry.CoverContainerEntryPart part`
- `IWeightedMap<WorldGenPrefabSupplier> prefabs`  
  _final_
- `int px`
- `int pz`
- `ZoneBiomeResult result`
- `ZoneBiomeResult result`
- `ZoneBiomeResult result`
- `int UNIQUE_ZONE_PLACEMENT_HEURISTIC_ITERATIONS`  
  _final_
- `Vector3i vec`
- `return vec`
- `WaterContainer waterContainer`
- `double x`
- `double x`
- `int x`
- `double z`
- `double z`
- `int z`
- `int zoneIndex`  
  _final_

#### Methods / Constructors

- **ctor** `eval(seed, x, z)`
- **ctor** `floor(x)`
- **ctor** `floor(z)`
- **ctor** `floor(x)`
- **ctor** `floor(z)`
- **ctor** `for(UniquePrefabContainer.UniquePrefabEntry entry : entries)`
- **ctor** `for(int i = 0; i < 8; i++)`
- **ctor** `for(CoverContainer.CoverContainerEntry coverContainerEntry : coverContainerEntries)`
- **ctor** `forceGeneration(seed, chunkGenerator)`
- **method** `Vector3i forceGeneration(int seed, @Nonnull ChunkGenerator chunkGenerator)`  
  _protected_
- **method** `return forceUniqueZonePlacement(seed, position, chunkGenerator)`
- **method** `Vector3i forceUniqueZonePlacement(int seed, @Nonnull Vector2i position, @Nonnull ChunkGenerator chunkGenerator)`  
  _protected_
- **method** `Vector3i generate(int seed, @Nullable Vector2i position, @Nonnull ChunkGenerator chunkGenerator, @Nonnull Random random, int maxFailed, @Nonnull UniquePrefabContainer.UniquePrefabEntry[] entries)`  
  _public_
- **method** `WorldGenPrefabSupplier generatePrefab(Random random)`  
  _public_
- **ctor** `get(random)`
- **ctor** `get(random)`
- **method** `PrefabCategory getCategory()`  
  _public_
- **method** `UniquePrefabConfiguration getConfiguration()`  
  _public_
- **method** `BlockFluidEntry getCoverInGroundAt(int seed, int x, int y, int z, @Nonnull Random random, @Nonnull Biome biome)`  
  _protected_
- **ctor** `getEntries()`
- **ctor** `getEntry()`
- **method** `int getHeight(int seed, @Nonnull ChunkGenerator chunkGenerator, @Nonnull Biome biome, int x, int z)`  
  _protected_
- **ctor** `getHeight(seed, x, z)`
- **ctor** `getHeightCondition()`
- **ctor** `getMaskProvider()`
- **ctor** `getMaxDistance()`
- **ctor** `getMaxHeight(seed, x, z)`
- **method** `String getName()`  
  _public_
- **method** `IWeightedMap<WorldGenPrefabSupplier> getPrefabs()`  
  _public_
- **ctor** `getTopBlockAt(seed, x, z)`
- **ctor** `getWaterContainer()`
- **ctor** `getX()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getY()`
- **ctor** `getZoneBiomeResultAt(seed, lx, lz)`
- **ctor** `getZoneBiomeResultAt(seed, lx, lz)`
- **ctor** `getZoneBiomeResultAt(seed, x, z)`
- **ctor** `if(position != null)`
- **ctor** `if(vec == null)`
- **ctor** `if(entry != null)`
- **method** `boolean isMatchingCover(int seed, @Nonnull CoverContainer.CoverContainerEntry coverContainerEntry, @Nonnull Random random, int x, int y, int z)`  
  _protected_
- **method** `boolean isMatchingHeight(int seed, int x, int z, Random random, int y)`  
  _protected_
- **method** `boolean isMatchingNoiseDensity(int seed, int x, int z)`  
  _protected_
- **method** `boolean isMatchingParentBlock(int seed, int x, int y, int z, @Nonnull Random random, @Nonnull ZoneBiomeResult zoneAndBiomeResult)`  
  _protected_
- **method** `Vector3i tryPlacement(int seed, @Nonnull ChunkGenerator chunkGenerator, @Nonnull Random random, @Nonnull UniquePrefabContainer.UniquePrefabEntry[] entries)`  
  _protected_
- **method** `public UniquePrefabGenerator(String name, PrefabCategory category, IWeightedMap<WorldGenPrefabSupplier> prefabs, UniquePrefabConfiguration configuration, int zoneIndex)`
- **method** `new Vector3i(lx, height, lz)`
- **method** `new Vector3i(lx, height, lz)`
- **method** `new Vector3i(x, height, z)`

