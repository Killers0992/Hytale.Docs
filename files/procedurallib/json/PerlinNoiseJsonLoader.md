# procedurallib/json/PerlinNoiseJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/PerlinNoiseJsonLoader.java`

## Types

### class `PerlinNoiseJsonLoader`

```java
public class PerlinNoiseJsonLoader extends SeedResource> /* */ extends JsonLoader<K, NoiseFunction> /* */
```

#### Fields

- `GeneralNoise.InterpolationMode DEFAULT_INTERPOLATION_MODE`  
  _final_
- `GeneralNoise.InterpolationMode interpolationMode`
- `String KEY_INTERPOLATION_MODE`  
  _final_

#### Methods / Constructors

- **ctor** `getFunction()`
- **method** `NoiseFunction load()`  
  _public_
- **method** `GeneralNoise.InterpolationFunction loadInterpolationFunction()`  
  _protected_
- **method** `public PerlinNoiseJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `GeneralNoise.InterpolationMode DEFAULT_INTERPOLATION_MODE`  
  _final_
- `String KEY_INTERPOLATION_MODE`  
  _final_

