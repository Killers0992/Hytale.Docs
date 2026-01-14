# procedurallib/json/NoiseHeightThresholdInterpreterJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/NoiseHeightThresholdInterpreterJsonLoader.java`

## Types

### class `NoiseHeightThresholdInterpreterJsonLoader`

```java
public class NoiseHeightThresholdInterpreterJsonLoader extends SeedResource> /* */ extends JsonLoader<K, NoiseHeightThresholdInterpreter> /* */
```

#### Fields

- `JsonArray array`
- `JsonArray array`
- `String ERROR_NO_KEYS`  
  _final_
- `String ERROR_NO_NOISE`  
  _final_
- `String ERROR_NO_THRESHOLDS`  
  _final_
- `int i`
- `int i`
- `IHeightThresholdInterpreter[] interpreters`
- `IHeightThresholdInterpreter[] interpreters`
- `return interpreters`
- `String KEY_KEYS`  
  _final_
- `String KEY_NOISE`  
  _final_
- `String KEY_THRESHOLDS`  
  _final_
- `float[] keys`
- `float[] keys`
- `return keys`
- `int length`  
  _final_

#### Methods / Constructors

- **ctor** `for(int i = 0; i < interpreters.length; i++)`
- **ctor** `for(int i = 0; i < keys.length; i++)`
- **ctor** `getAsFloat()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `has("Thresholds")`
- **method** `new IllegalArgumentException("Keys and Thresholds array do not have the same length!")`
- **method** `new IllegalStateException("Could not find noise map data in NoiseHeightThresholdInterpreter. Keyword: Noise")`
- **method** `new IllegalStateException("Could not find threshold data in NoiseHeightThresholdInterpreter. Keyword: Thresholds")`
- **method** `new IllegalStateException("Could not find key data in NoiseHeightThresholdInterpreter. Keyword: Keys")`
- **method** `NoiseHeightThresholdInterpreter load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `loadInterpreters()`
- **method** `IHeightThresholdInterpreter[] loadInterpreters()`  
  _protected_
- **ctor** `loadKeys()`
- **method** `float[] loadKeys()`  
  _protected_
- **method** `NoiseProperty loadNoise()`  
  _protected_
- **method** `public NoiseHeightThresholdInterpreterJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, int length)`
- **method** `boolean shouldHandle(@Nonnull JsonObject jsonObject)`  
  _static_

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_NO_KEYS`  
  _final_
- `String ERROR_NO_NOISE`  
  _final_
- `String ERROR_NO_THRESHOLDS`  
  _final_
- `String KEY_KEYS`  
  _final_
- `String KEY_NOISE`  
  _final_
- `String KEY_THRESHOLDS`  
  _final_

