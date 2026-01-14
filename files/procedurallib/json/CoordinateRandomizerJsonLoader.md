# procedurallib/json/CoordinateRandomizerJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/CoordinateRandomizerJsonLoader.java`

## Types

### class `CoordinateRandomizerJsonLoader`

```java
public class CoordinateRandomizerJsonLoader extends SeedResource> /* */ extends JsonLoader<K, ICoordinateRandomizer> /* */
```

#### Fields

- `double amplitude`
- `JsonArray array`
- `CoordinateRandomizer coordinateRandomizer`
- `CoordinateRandomizer.AmplitudeNoiseProperty[] generators`
- `return generators`
- `int i`
- `String KEY_GENERATORS`  
  _final_
- `String KEY_GENERATORS_AMPLITUDE`  
  _final_
- `JsonObject object`
- `NoiseProperty property`
- `RotatedCoordinateRandomizer rotatedCoordinateRandomizer`
- `CoordinateRotator rotation`
- `String SEED_X_NOISE_SUFFIX`  
  _final_
- `String SEED_Y_NOISE_SUFFIX`  
  _final_
- `String SEED_Z_NOISE_SUFFIX`  
  _final_

#### Methods / Constructors

- **ctor** `AmplitudeNoiseProperty(property, amplitude)`
- **method** `public CoordinateRandomizerJsonLoader(SeedString<K> seed, Path dataFolder, JsonElement json)`
- **ctor** `for(int i = 0; i < array.size()`
- **ctor** `getAsDouble()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonObject()`
- **method** `ICoordinateRandomizer load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **method** `CoordinateRandomizer.AmplitudeNoiseProperty[] loadGenerators(@Nonnull String seedSuffix)`  
  _protected_
- **method** `return loadRandomizer()`
- **method** `ICoordinateRandomizer loadRandomizer()`  
  _protected_
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String KEY_GENERATORS`  
  _final_
- `String KEY_GENERATORS_AMPLITUDE`  
  _final_
- `String SEED_X_NOISE_SUFFIX`  
  _final_
- `String SEED_Y_NOISE_SUFFIX`  
  _final_
- `String SEED_Z_NOISE_SUFFIX`  
  _final_

