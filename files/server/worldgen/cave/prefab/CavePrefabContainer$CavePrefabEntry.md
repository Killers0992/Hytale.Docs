# server/worldgen/cave/prefab/CavePrefabContainer$CavePrefabEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/prefab/CavePrefabContainer$CavePrefabEntry.java`

## Types

### class `CavePrefabEntry`

```java
public class CavePrefabEntry
```

#### Fields

- `IIntCondition biomeMask`  
  _final_
- `BlockMaskCondition blockMask`  
  _final_
- `CavePrefabConfig config`  
  _final_
- `IDoubleCoordinateHashSupplier displacementSupplier`  
  _final_
- `ICoordinateRndCondition heightCondition`  
  _final_
- `IDoubleRange iterations`  
  _final_
- `ICoordinateCondition maskCondition`  
  _final_
- `CavePrefabPlacement placement`  
  _final_
- `IWeightedMap<WorldGenPrefabSupplier> prefabs`  
  _final_
- `PrefabRotation[] rotations`  
  _final_
- `int y`

#### Methods / Constructors

- **method** `public CavePrefabConfig(PrefabRotation[] rotations, CavePrefabPlacement placement, IIntCondition biomeMask, BlockMaskCondition blockMask, IDoubleRange iterations, IDoubleCoordinateHashSupplier displacementSupplier, ICoordinateCondition maskCondition, ICoordinateRndCondition heightCondition)`
- **method** `public CavePrefabEntry(IWeightedMap<WorldGenPrefabSupplier> prefabs, CavePrefabConfig config)`
- **ctor** `eval(seed, x, z)`
- **ctor** `eval(seed, x, z, y, random)`
- **ctor** `generate(seed, x, z, caveNode)`
- **ctor** `get(random)`
- **method** `IIntCondition getBiomeMask()`  
  _public_
- **method** `BlockMaskCondition getBlockMask()`  
  _public_
- **method** `CavePrefabConfig getConfig()`  
  _public_
- **method** `double getDisplacement(int seed, int x, int z, @Nonnull CaveNode caveNode)`  
  _public_
- **method** `int getHeight(int seed, int x, int z, @Nonnull CaveNode caveNode)`  
  _public_
- **method** `int getIterations(double random)`  
  _public_
- **method** `WorldGenPrefabSupplier getPrefab(double random)`  
  _public_
- **method** `IWeightedMap<WorldGenPrefabSupplier> getPrefabs()`  
  _public_
- **method** `PrefabRotation getRotation(@Nonnull Random random)`  
  _public_
- **ctor** `if(y == -1)`
- **method** `boolean isMatchingBiome(@Nonnull Biome biome)`  
  _public_
- **method** `boolean isMatchingHeight(int seed, int x, int y, int z, Random random)`  
  _public_
- **method** `boolean isMatchingNoiseDensity(int seed, int x, int z)`  
  _public_

### class `CavePrefabConfig`

```java
static class CavePrefabConfig
```

#### Fields

- `IIntCondition biomeMask`  
  _final_
- `BlockMaskCondition blockMask`  
  _final_
- `IDoubleCoordinateHashSupplier displacementSupplier`  
  _final_
- `ICoordinateRndCondition heightCondition`  
  _final_
- `IDoubleRange iterations`  
  _final_
- `ICoordinateCondition maskCondition`  
  _final_
- `CavePrefabPlacement placement`  
  _final_
- `PrefabRotation[] rotations`  
  _final_
- `int y`

#### Methods / Constructors

- **method** `public CavePrefabConfig(PrefabRotation[] rotations, CavePrefabPlacement placement, IIntCondition biomeMask, BlockMaskCondition blockMask, IDoubleRange iterations, IDoubleCoordinateHashSupplier displacementSupplier, ICoordinateCondition maskCondition, ICoordinateRndCondition heightCondition)`
- **ctor** `eval(seed, x, z)`
- **ctor** `eval(seed, x, z, y, random)`
- **ctor** `generate(seed, x, z, caveNode)`
- **method** `IIntCondition getBiomeMask()`  
  _public_
- **method** `BlockMaskCondition getBlockMask()`  
  _public_
- **method** `double getDisplacement(int seed, int x, int z, @Nonnull CaveNode caveNode)`  
  _public_
- **method** `int getHeight(int seed, int x, int z, @Nonnull CaveNode caveNode)`  
  _public_
- **method** `int getIterations(double random)`  
  _public_
- **method** `PrefabRotation getRotation(@Nonnull Random random)`  
  _public_
- **ctor** `if(y == -1)`
- **method** `boolean isMatchingBiome(@Nonnull Biome biome)`  
  _public_
- **method** `boolean isMatchingHeight(int seed, int x, int y, int z, Random random)`  
  _public_
- **method** `boolean isMatchingNoiseDensity(int seed, int x, int z)`  
  _public_

