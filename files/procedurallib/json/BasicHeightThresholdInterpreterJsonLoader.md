# procedurallib/json/BasicHeightThresholdInterpreterJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/BasicHeightThresholdInterpreterJsonLoader.java`

## Types

### class `BasicHeightThresholdInterpreterJsonLoader`

```java
public class BasicHeightThresholdInterpreterJsonLoader extends SeedResource> /* */ extends JsonLoader<K, BasicHeightThresholdInterpreter> /* */
```

#### Fields

- `String ERROR_NO_POSITIONS`  
  _final_
- `String ERROR_NO_VALUES`  
  _final_
- `int i`
- `int i`
- `String KEY_POSITIONS`  
  _final_
- `String KEY_VALUES`  
  _final_
- `int length`  
  _final_
- `int[] positions`
- `return positions`
- `JsonArray terrainNoiseKeyPositionsJson`
- `JsonArray terrainNoiseKeyThresholdsJson`
- `float[] thresholds`
- `return thresholds`

#### Methods / Constructors

- **method** `public BasicHeightThresholdInterpreterJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, int length)`
- **ctor** `for(int i = 0; i < positions.length; i++)`
- **ctor** `for(int i = 0; i < thresholds.length; i++)`
- **ctor** `getAsFloat()`
- **ctor** `getAsInt()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **method** `new IllegalStateException("Could not find position data in HeightThresholdInterpreter. Keyword: Positions")`
- **method** `new IllegalStateException("Could not find value data in HeightThresholdInterpreter. Keyword: Values")`
- **method** `BasicHeightThresholdInterpreter load()`  
  _public_
- **method** `int[] loadPositions()`  
  _protected_
- **method** `float[] loadValues()`  
  _protected_

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_NO_POSITIONS`  
  _final_
- `String ERROR_NO_VALUES`  
  _final_
- `String KEY_POSITIONS`  
  _final_
- `String KEY_VALUES`  
  _final_

