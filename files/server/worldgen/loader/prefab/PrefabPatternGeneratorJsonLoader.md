# server/worldgen/loader/prefab/PrefabPatternGeneratorJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/prefab/PrefabPatternGeneratorJsonLoader.java`

## Types

### class `PrefabPatternGeneratorJsonLoader`

```java
public class PrefabPatternGeneratorJsonLoader extends JsonLoader<SeedStringResource, PrefabPatternGenerator>
```

#### Fields

- `JsonArray array`
- `LongSet biomeSet`
- `ResolvedBlockArray blockArray`
- `BlockPlacementMask blockPlacementMask`
- `String category`
- `ConstantBlockFluidCondition constantBlockFluidCondition`
- `ConstantCoordinateDoubleSupplier constantCoordinateDoubleSupplier`
- `FileLoadingContext context`  
  _final_
- `boolean deepSearch`
- `return deepSearch`
- `Integer DEFAULT_EXCLUSION_RADIUS`  
  _final_
- `Integer DEFAULT_MAX_SIZE`  
  _final_
- `Boolean DEFAULT_SUBMERGE`  
  _final_
- `DefaultBlockMaskCondition defaultBlockMaskCondition`
- `DefaultCoordinateRndCondition defaultCoordinateRndCondition`
- `String ERROR_DEEP_SEARCH`  
  _final_
- `String ERROR_NO_GRID_GENERATOR`  
  _final_
- `HashSetBlockFluidCondition hashSetBlockFluidCondition`
- `HeightCondition heightCondition`
- `IHeightThresholdInterpreter heightThreshold`
- `return heightThreshold`
- `IHeightThresholdInterpreter heightThresholds`
- `int i`
- `String KEY_CATEGORY`  
  _final_
- `String KEY_DEEP_SEARCH`  
  _final_
- `String KEY_DISPLACEMENT`  
  _final_
- `String KEY_EXCLUSION_RADIUS`  
  _final_
- `String KEY_FIT_HEIGHTMAP`  
  _final_
- `String KEY_GRID_GENERATOR`  
  _final_
- `String KEY_HEIGHT_THRESHOLD`  
  _final_
- `String KEY_MASK`  
  _final_
- `String KEY_MAX_SIZE`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_ON_WATER`  
  _final_
- `String KEY_PARENT`  
  _final_
- `String KEY_ROTATIONS`  
  _final_
- `String KEY_SUBMERGE`  
  _final_
- `String name`
- `String name`
- `return null`
- `PrefabRotation[] prefabRotations`
- `return prefabRotations`
- `PrefabRotation[] prefabRotations`
- `return prefabRotations`
- `RandomCoordinateDoubleSupplier randomCoordinateDoubleSupplier`

#### Methods / Constructors

- **ctor** `booleanValue()`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `for(int i = 0; i < prefabRotations.length; i++)`
- **ctor** `get(category)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getEntrySet()`
- **method** `new HashSetBlockFluidCondition(biomeSet)`
- **method** `new HeightCondition(thresholdInterpreter)`
- **ctor** `if(thresholdInterpreter != null)`
- **ctor** `if(element == null)`
- **method** `new IllegalArgumentException("Could not find point generator to place prefabs at! Keyword: GridGenerator")`
- **method** `new IllegalArgumentException("DeepSearch is enabled but HeightThreshold is not set!")`
- **method** `new IllegalArgumentException("Array for rotations must be greater than 0 or left away to allow random rotation.")`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **method** `PrefabPatternGenerator load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `PrefabCategory loadCategory()`  
  _protected_
- **method** `boolean loadDeepSearch(@Nonnull IHeightThresholdInterpreter interpreter)`  
  _protected_
- **method** `ICoordinateDoubleSupplier loadDisplacement()`  
  _protected_
- **method** `int loadExclusionRadius()`  
  _protected_
- **method** `boolean loadFitHeightmap()`  
  _protected_
- **method** `ICoordinateRndCondition loadHeightCondition(@Nullable IHeightThresholdInterpreter thresholdInterpreter)`  
  _protected_
- **ctor** `loadHeightThresholds()`
- **method** `IHeightThresholdInterpreter loadHeightThresholds()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `BlockMaskCondition loadMask()`  
  _protected_
- **method** `int loadMaxSize()`  
  _protected_
- **method** `boolean loadOnWater()`  
  _protected_
- **method** `IBlockFluidCondition loadParent()`  
  _protected_
- **method** `IPointGenerator loadPattern()`  
  _protected_
- **method** `PrefabRotation[] loadRotations()`  
  _protected_
- **method** `PrefabRotation[] loadRotations(@Nullable JsonElement element)`  
  _static_
- **method** `boolean loadSubmerge()`  
  _protected_
- **ctor** `log("Could not find prefab category: %s, defaulting to None", category)`
- **ctor** `mustGetString("Category", "")`
- **method** `public PrefabPatternGeneratorJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, FileLoadingContext context)`
- **ctor** `valueOf(name)`
- **ctor** `valueOf(name)`
- **ctor** `valueOf(5)`
- **ctor** `valueOf(0)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `Integer DEFAULT_EXCLUSION_RADIUS`  
  _final_
- `Integer DEFAULT_MAX_SIZE`  
  _final_
- `Boolean DEFAULT_SUBMERGE`  
  _final_
- `String ERROR_DEEP_SEARCH`  
  _final_
- `String ERROR_NO_GRID_GENERATOR`  
  _final_
- `String KEY_CATEGORY`  
  _final_
- `String KEY_DEEP_SEARCH`  
  _final_
- `String KEY_DISPLACEMENT`  
  _final_
- `String KEY_EXCLUSION_RADIUS`  
  _final_
- `String KEY_FIT_HEIGHTMAP`  
  _final_
- `String KEY_GRID_GENERATOR`  
  _final_
- `String KEY_HEIGHT_THRESHOLD`  
  _final_
- `String KEY_MASK`  
  _final_
- `String KEY_MAX_SIZE`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_ON_WATER`  
  _final_
- `String KEY_PARENT`  
  _final_
- `String KEY_ROTATIONS`  
  _final_
- `String KEY_SUBMERGE`  
  _final_

#### Methods / Constructors

- **ctor** `valueOf(5)`
- **ctor** `valueOf(0)`

