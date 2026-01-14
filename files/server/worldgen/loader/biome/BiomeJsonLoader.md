# server/worldgen/loader/biome/BiomeJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/biome/BiomeJsonLoader.java`

## Types

### class `BiomeJsonLoader`

```java
abstract class BiomeJsonLoader extends JsonLoader<SeedStringResource, Biome>
```

#### Fields

- `BiomeFileContext biomeContext`  
  _final_
- `Pattern COLOR_PREFIX_PATTERN`  
  _final_
- `String ERROR_COVER_CONTAINER`  
  _final_
- `String ERROR_ENVIRONMENT_CONTAINER`  
  _final_
- `String ERROR_FADE_CONTAINER`  
  _final_
- `String ERROR_HEIGHT_CONTAINER`  
  _final_
- `String ERROR_LAYER_CONTAINER`  
  _final_
- `String ERROR_NO_LAYER_CONTAINER`  
  _final_
- `String ERROR_PREFAB_CONTAINER`  
  _final_
- `String ERROR_TINT_CONTAINER`  
  _final_
- `String ERROR_WATER_CONTAINER`  
  _final_
- `FileLoadingContext fileContext`  
  _final_
- `NoiseProperty heightmapNoise`
- `return heightmapNoise`
- `BiomeInterpolation interpolation`
- `return interpolation`
- `String KEY_COVERS`  
  _final_
- `String KEY_ENVIRONMENT`  
  _final_
- `String KEY_FADE`  
  _final_
- `String KEY_HEIGHTMAP_NOISE`  
  _final_
- `String KEY_INTERPOLATION`  
  _final_
- `String KEY_LAYERS`  
  _final_
- `String KEY_MAP_COLOR`  
  _final_
- `String KEY_PREFABS`  
  _final_
- `String KEY_TERRAIN_HEIGHT_THRESHOLD`  
  _final_
- `String KEY_TINT`  
  _final_
- `String KEY_WATER`  
  _final_
- `PrefabContainer prefabContainer`
- `return prefabContainer`
- `int rgb`
- `return rgb`
- `String tintString`

#### Methods / Constructors

- **method** `public BiomeJsonLoader(SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, BiomeFileContext biomeContext)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `compile("0x|#")`
- **method** `new Error("Failed to load height threshold container", e)`
- **method** `new Error("Failed to load cover container", e)`
- **method** `new Error("Failed to load fade container", e)`
- **method** `new Error("Failed to load layer container", e)`
- **method** `new Error("Failed to load prefab container", e)`
- **method** `new Error("Failed to load tint container", e)`
- **method** `new Error("Failed to load environment container", e)`
- **method** `new Error("Failed to load water container", e)`
- **method** `int getColor(@Nonnull String string)`  
  _static_
- **ctor** `getParentContext()`
- **method** `new IllegalArgumentException("LayerContainer is not defined in Biome!")`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `int loadColor()`  
  _protected_
- **method** `CoverContainer loadCoverContainer()`  
  _protected_
- **method** `EnvironmentContainer loadEnvironmentContainer()`  
  _protected_
- **method** `FadeContainer loadFadeContainer()`  
  _protected_
- **method** `NoiseProperty loadHeightmapNoise()`  
  _protected_
- **method** `BiomeInterpolation loadInterpolation()`  
  _protected_
- **method** `LayerContainer loadLayerContainers()`  
  _protected_
- **method** `PrefabContainer loadPrefabContainer()`  
  _protected_
- **method** `IHeightThresholdInterpreter loadTerrainHeightThreshold()`  
  _protected_
- **method** `TintContainer loadTintContainer()`  
  _protected_
- **method** `WaterContainer loadWaterContainer()`  
  _protected_
- **ctor** `parseInt(tintString, 16)`
- **ctor** `replaceFirst("")`
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_COVER_CONTAINER`  
  _final_
- `String ERROR_ENVIRONMENT_CONTAINER`  
  _final_
- `String ERROR_FADE_CONTAINER`  
  _final_
- `String ERROR_HEIGHT_CONTAINER`  
  _final_
- `String ERROR_LAYER_CONTAINER`  
  _final_
- `String ERROR_NO_LAYER_CONTAINER`  
  _final_
- `String ERROR_PREFAB_CONTAINER`  
  _final_
- `String ERROR_TINT_CONTAINER`  
  _final_
- `String ERROR_WATER_CONTAINER`  
  _final_
- `String KEY_COVERS`  
  _final_
- `String KEY_ENVIRONMENT`  
  _final_
- `String KEY_FADE`  
  _final_
- `String KEY_HEIGHTMAP_NOISE`  
  _final_
- `String KEY_INTERPOLATION`  
  _final_
- `String KEY_LAYERS`  
  _final_
- `String KEY_MAP_COLOR`  
  _final_
- `String KEY_PREFABS`  
  _final_
- `String KEY_TERRAIN_HEIGHT_THRESHOLD`  
  _final_
- `String KEY_TINT`  
  _final_
- `String KEY_WATER`  
  _final_

