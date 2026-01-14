# server/worldgen/loader/climate/ContinentThresholdsJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/climate/ContinentThresholdsJsonLoader.java`

## Types

### class `ContinentThresholdsJsonLoader`

```java
public class ContinentThresholdsJsonLoader extends SeedResource> /* */ extends JsonLoader<K, ClimateNoise.Thresholds> /* */
```

#### Fields

- `Double DEFAULT_BEACH_SIZE`  
  _final_
- `Double DEFAULT_ISLAND`  
  _final_
- `Double DEFAULT_LAND`  
  _final_
- `Double DEFAULT_SHALLOW_OCEAN_SIZE`  
  _final_
- `String KEY_BEACH_SIZE`  
  _final_
- `String KEY_ISLAND`  
  _final_
- `String KEY_LAND`  
  _final_
- `String KEY_SHALLOW_OCEAN_SIZE`  
  _final_

#### Methods / Constructors

- **method** `public ContinentThresholdsJsonLoader(SeedString<K> seed, Path dataFolder, JsonElement json)`
- **ctor** `doubleValue()`
- **ctor** `doubleValue()`
- **ctor** `doubleValue()`
- **ctor** `doubleValue()`
- **method** `ClimateNoise.Thresholds load()`  
  _public_
- **method** `double loadBeachSize()`  
  _protected_
- **method** `double loadIslandThreshold()`  
  _protected_
- **method** `double loadLandThreshold()`  
  _protected_
- **method** `double loadShallowOceanSize()`  
  _protected_
- **ctor** `super(seed, dataFolder, json)`
- **ctor** `valueOf(0.5D)`
- **ctor** `valueOf(0.8D)`
- **ctor** `valueOf(0.05D)`
- **ctor** `valueOf(0.15D)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `Double DEFAULT_BEACH_SIZE`  
  _final_
- `Double DEFAULT_ISLAND`  
  _final_
- `Double DEFAULT_LAND`  
  _final_
- `Double DEFAULT_SHALLOW_OCEAN_SIZE`  
  _final_
- `String KEY_BEACH_SIZE`  
  _final_
- `String KEY_ISLAND`  
  _final_
- `String KEY_LAND`  
  _final_
- `String KEY_SHALLOW_OCEAN_SIZE`  
  _final_

#### Methods / Constructors

- **ctor** `valueOf(0.5D)`
- **ctor** `valueOf(0.8D)`
- **ctor** `valueOf(0.05D)`
- **ctor** `valueOf(0.15D)`

