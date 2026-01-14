# server/worldgen/loader/cave/CavePrefabConfigJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/CavePrefabConfigJsonLoader.java`

## Types

### class `CavePrefabConfigJsonLoader`

```java
public class CavePrefabConfigJsonLoader extends JsonLoader<SeedStringResource, CavePrefabContainer.CavePrefabEntry.CavePrefabConfig>
```

#### Fields

- `JsonArray array`
- `BlockPlacementMask blockPlacementMask`
- `ConstantDoubleCoordinateHashSupplier constantDoubleCoordinateHashSupplier`
- `ConstantIntCondition constantIntCondition`
- `ZoneFileContext context`
- `DefaultBlockMaskCondition defaultBlockMaskCondition`
- `DefaultCoordinateRndCondition defaultCoordinateRndCondition`
- `DoubleRangeCoordinateHashSupplier doubleRangeCoordinateHashSupplier`
- `JsonElement element`
- `String ERROR_ROTATIONS_MUST_POSITIVE`  
  _final_
- `String ERROR_ROTATIONS_UNKOWN`  
  _final_
- `String ERROR_ROTATIONS_UNKOWN_TYPE`  
  _final_
- `HeightCondition heightCondition`
- `int i`
- `IIntCondition iIntCondition`
- `return iIntCondition`
- `String KEY_BIOME_MASK`  
  _final_
- `String KEY_BLOCK_MASK`  
  _final_
- `String KEY_DISPLACEMENT`  
  _final_
- `String KEY_HEIGHT_THRESHOLD`  
  _final_
- `String KEY_ITERATIONS`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_PLACEMENT`  
  _final_
- `String KEY_ROTATIONS`  
  _final_
- `String name`
- `String name`
- `CavePrefabPlacement placement`
- `return placement`
- `PrefabRotation[] prefabRotations`
- `return prefabRotations`
- `String SEED_STRING_BIOME_MASK_TYPE`  
  _final_
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **method** `public CavePrefabConfigJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, ZoneFileContext zoneContext)`
- **ctor** `for(int i = 0; i < prefabRotations.length; i++)`
- **ctor** `get("Rotations")`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **method** `new IllegalArgumentException("Array for rotations must have at least one entry or left away to allow random rotation")`
- **method** `CavePrefabContainer.CavePrefabEntry.CavePrefabConfig load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `IIntCondition loadBiomeMask()`  
  _protected_
- **method** `BlockMaskCondition loadBlockMask()`  
  _protected_
- **method** `IDoubleCoordinateHashSupplier loadDisplacementSupplier()`  
  _protected_
- **method** `ICoordinateRndCondition loadHeightCondition()`  
  _protected_
- **method** `IDoubleRange loadIterations()`  
  _protected_
- **method** `ICoordinateCondition loadNoiseCondition()`  
  _protected_
- **method** `CavePrefabPlacement loadPlacement()`  
  _protected_
- **method** `PrefabRotation[] loadRotations()`  
  _protected_
- **ctor** `matchContext(this.json, "BiomeMask")`
- **ctor** `valueOf(name)`
- **ctor** `valueOf(name)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_ROTATIONS_MUST_POSITIVE`  
  _final_
- `String ERROR_ROTATIONS_UNKOWN`  
  _final_
- `String ERROR_ROTATIONS_UNKOWN_TYPE`  
  _final_
- `String KEY_BIOME_MASK`  
  _final_
- `String KEY_BLOCK_MASK`  
  _final_
- `String KEY_DISPLACEMENT`  
  _final_
- `String KEY_HEIGHT_THRESHOLD`  
  _final_
- `String KEY_ITERATIONS`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_PLACEMENT`  
  _final_
- `String KEY_ROTATIONS`  
  _final_
- `String SEED_STRING_BIOME_MASK_TYPE`  
  _final_

