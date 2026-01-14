# procedurallib/json/BlendNoisePropertyJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/BlendNoisePropertyJsonLoader.java`

## Types

### class `BlendNoisePropertyJsonLoader`

```java
public class BlendNoisePropertyJsonLoader extends SeedResource> /* */ extends JsonLoader<K, BlendNoiseProperty> /* */
```

#### Fields

- `NoiseProperty alpha`
- `JsonArray EMPTY_ARRAY`  
  _final_
- `int i`
- `int i`
- `int i`
- `String KEY_ALPHA`  
  _final_
- `String KEY_NOISE`  
  _final_
- `String KEY_THRESHOLDS`  
  _final_
- `NoiseProperty[] noise`
- `JsonArray noise`
- `NoiseProperty[] noises`
- `return noises`
- `double previous`
- `double[] thresholds`
- `JsonArray thresholds`
- `double[] values`
- `return values`

#### Methods / Constructors

- **method** `new BlendNoiseProperty(alpha, noise, thresholds)`
- **method** `public BlendNoisePropertyJsonLoader(SeedString<K> seed, Path dataFolder, @Nullable JsonElement json)`
- **ctor** `doubleValue()`
- **ctor** `for(int i = 0; i < noise.size()`
- **ctor** `for(int i = 0; i < thresholds.size()`
- **ctor** `for(int i = 0; i < thresholds.length; i++)`
- **ctor** `if(noises.length != thresholds.length)`
- **ctor** `if(thresholds[i] <= previous)`
- **method** `new IllegalStateException("Number of noises must match number of thresholds")`
- **method** `new IllegalStateException("Thresholds must be in ascending order and cannot be equal")`
- **method** `new JsonArray()`
- **method** `BlendNoiseProperty load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `loadAlpha()`
- **method** `NoiseProperty loadAlpha()`  
  _protected_
- **ctor** `loadNoise()`
- **method** `NoiseProperty[] loadNoise()`  
  _protected_
- **ctor** `loadThresholds()`
- **method** `double[] loadThresholds()`  
  _protected_
- **ctor** `mustGetArray("Noise", Constants.EMPTY_ARRAY)`
- **ctor** `mustGetArray("Thresholds", Constants.EMPTY_ARRAY)`
- **ctor** `super(seed, dataFolder, json)`
- **ctor** `validate(noise, thresholds)`
- **method** `void validate(NoiseProperty[] noises, double[] thresholds)`  
  _static_

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `JsonArray EMPTY_ARRAY`  
  _final_
- `String KEY_ALPHA`  
  _final_
- `String KEY_NOISE`  
  _final_
- `String KEY_THRESHOLDS`  
  _final_

#### Methods / Constructors

- **method** `new JsonArray()`

