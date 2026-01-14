# server/worldgen/loader/prefab/unique/UniquePrefabConfigurationJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/prefab/unique/UniquePrefabConfigurationJsonLoader.java`

## Types

### class `UniquePrefabConfigurationJsonLoader`

```java
public class UniquePrefabConfigurationJsonLoader extends JsonLoader<SeedStringResource, UniquePrefabConfiguration> /* */
```

#### Fields

- `LongSet biomeSet`
- `ResolvedBlockArray blockArray`
- `BlockPlacementMask blockPlacementMask`
- `ConstantBlockFluidCondition constantBlockFluidCondition`
- `ConstantIntCondition constantIntCondition`
- `double DEFAULT_EXCLUSION_RADIUS`  
  _final_
- `int DEFAULT_MAX_ATTEMPTS`  
  _final_
- `double DEFAULT_MAX_DISTANCE`  
  _final_
- `Boolean DEFAULT_SUBMERGE`  
  _final_
- `double DEFAULT_ZONE_BORDER_EXCLUSION`  
  _final_
- `DefaultBlockMaskCondition defaultBlockMaskCondition`
- `int environment`
- `return environment`
- `String environmentId`
- `String ERROR_BIOME_ERROR_MASK`  
  _final_
- `String ERROR_LOADING_ENVIRONMENT`  
  _final_
- `String ERROR_NO_ANCHOR`  
  _final_
- `HashSetBlockFluidCondition hashSetBlockFluidCondition`
- `ICoordinateRndCondition heightCondition`
- `HeightCondition heightCondition1`
- `JsonObject heightThresholdObject`
- `IIntCondition iIntCondition`
- `return iIntCondition`
- `String KEY_ANCHOR`  
  _final_
- `String KEY_BIOME_MASK`  
  _final_
- `String KEY_BORDER_EXCLUSION`  
  _final_
- `String KEY_ENVIRONMENT`  
  _final_
- `String KEY_EXCLUSION_RADIUS`  
  _final_
- `String KEY_FIT_HEIGHTMAP`  
  _final_
- `String KEY_HEIGHT_THRESHOLD`  
  _final_
- `String KEY_IS_SPAWN`  
  _final_
- `String KEY_MASK`  
  _final_
- `String KEY_MAX_ATTEMPTS`  
  _final_
- `String KEY_MAX_DISTANCE`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_ON_WATER`  
  _final_
- `String KEY_PARENT`  
  _final_
- `String KEY_SHOW_ON_MAP`  
  _final_
- `String KEY_SPAWN_OFFSET`  
  _final_
- `String KEY_SUBMERGE`  
  _final_
- `Vector3d offset`
- `return offset`
- `PrefabRotation[] prefabRotations`
- `return prefabRotations`
- `String SEED_STRING_BIOME_MASK_TYPE`  
  _final_
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **ctor** `booleanValue()`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsString()`
- **ctor** `getEntrySet()`
- **ctor** `getIndex(environmentId)`
- **method** `new HashSetBlockFluidCondition(biomeSet)`
- **method** `new IllegalArgumentException("Could not find anchor for Unique prefab generator")`
- **method** `UniquePrefabConfiguration load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `Vector2d loadAnchor()`  
  _protected_
- **method** `IIntCondition loadBiomeMask()`  
  _protected_
- **method** `int loadEnvironment()`  
  _protected_
- **method** `double loadExclusionRadius()`  
  _protected_
- **method** `boolean loadFitHeightmap()`  
  _protected_
- **method** `ICoordinateRndCondition loadHeightThresholds()`  
  _protected_
- **method** `boolean loadIsSpawn()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `BlockMaskCondition loadMask()`  
  _protected_
- **method** `int loadMaxAttempts()`  
  _protected_
- **method** `double loadMaxDistance()`  
  _protected_
- **method** `boolean loadOnWater()`  
  _protected_
- **method** `IBlockFluidCondition loadParent()`  
  _protected_
- **method** `PrefabRotation[] loadRotations()`  
  _protected_
- **method** `boolean loadShowOnMap()`  
  _protected_
- **method** `Vector3d loadSpawnOffset()`  
  _protected_
- **method** `boolean loadSubmerge()`  
  _protected_
- **method** `double loadZoneBorderExclusion()`  
  _protected_
- **ctor** `super(seed, dataFolder, json)`
- **method** `public UniquePrefabConfigurationJsonLoader(SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, ZoneFileContext zoneContext)`
- **method** `new Vector3d(0.0D, -5000.0D, 0.0D)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `double DEFAULT_EXCLUSION_RADIUS`  
  _final_
- `int DEFAULT_MAX_ATTEMPTS`  
  _final_
- `double DEFAULT_MAX_DISTANCE`  
  _final_
- `Boolean DEFAULT_SUBMERGE`  
  _final_
- `double DEFAULT_ZONE_BORDER_EXCLUSION`  
  _final_
- `String ERROR_BIOME_ERROR_MASK`  
  _final_
- `String ERROR_LOADING_ENVIRONMENT`  
  _final_
- `String ERROR_NO_ANCHOR`  
  _final_
- `String KEY_ANCHOR`  
  _final_
- `String KEY_BIOME_MASK`  
  _final_
- `String KEY_BORDER_EXCLUSION`  
  _final_
- `String KEY_ENVIRONMENT`  
  _final_
- `String KEY_EXCLUSION_RADIUS`  
  _final_
- `String KEY_FIT_HEIGHTMAP`  
  _final_
- `String KEY_HEIGHT_THRESHOLD`  
  _final_
- `String KEY_IS_SPAWN`  
  _final_
- `String KEY_MASK`  
  _final_
- `String KEY_MAX_ATTEMPTS`  
  _final_
- `String KEY_MAX_DISTANCE`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_ON_WATER`  
  _final_
- `String KEY_PARENT`  
  _final_
- `String KEY_SHOW_ON_MAP`  
  _final_
- `String KEY_SPAWN_OFFSET`  
  _final_
- `String KEY_SUBMERGE`  
  _final_
- `String SEED_STRING_BIOME_MASK_TYPE`  
  _final_

