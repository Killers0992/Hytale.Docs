# server/worldgen/loader/climate/ClimateNoiseJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/climate/ClimateNoiseJsonLoader.java`

## Types

### class `ClimateNoiseJsonLoader`

```java
public class ClimateNoiseJsonLoader extends SeedResource> /* */ extends JsonLoader<K, ClimateNoise> /* */
```

#### Fields

- `String KEY_CONTINENT`  
  _final_
- `String KEY_GRID`  
  _final_
- `String KEY_NOISE`  
  _final_
- `String KEY_THRESHOLDS`  
  _final_

#### Methods / Constructors

- **method** `public ClimateNoiseJsonLoader(SeedString<K> seed, Path dataFolder, JsonElement json)`
- **method** `ClimateNoise load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `NoiseProperty loadContinentNoise()`  
  _protected_
- **method** `ClimateNoise.Grid loadGrid()`  
  _protected_
- **method** `NoiseProperty loadIntensityNoise()`  
  _protected_
- **method** `NoiseProperty loadTemperatureNoise()`  
  _protected_
- **method** `ClimateNoise.Thresholds loadThresholds()`  
  _protected_
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String KEY_CONTINENT`  
  _final_
- `String KEY_GRID`  
  _final_
- `String KEY_NOISE`  
  _final_
- `String KEY_THRESHOLDS`  
  _final_

