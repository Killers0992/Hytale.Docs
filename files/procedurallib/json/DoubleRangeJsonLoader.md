# procedurallib/json/DoubleRangeJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/DoubleRangeJsonLoader.java`

## Types

### class `DoubleRangeJsonLoader`

```java
public class DoubleRangeJsonLoader extends SeedResource> /* */ extends JsonLoader<K, IDoubleRange> /* */
```

#### Fields

- `JsonArray array`
- `double default1`  
  _final_
- `double default2`  
  _final_
- `String ERROR_ARRAY_SIZE`  
  _final_
- `String ERROR_NO_MAX`  
  _final_
- `String ERROR_NO_MIN`  
  _final_
- `DoubleToDoubleFunction function`  
  _final_
- `int i`
- `String KEY_MAX`  
  _final_
- `String KEY_MIN`  
  _final_
- `String KEY_THRESHOLDS`  
  _final_
- `String KEY_VALUES`  
  _final_
- `double max`
- `double min`
- `double[] thresholds`
- `JsonArray thresholdsJson`
- `double[] values`
- `JsonArray valuesJson`

#### Methods / Constructors

- **method** `public DoubleRangeJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json)`
- **method** `public DoubleRangeJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, DoubleToDoubleFunction function)`
- **method** `public DoubleRangeJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, double default1)`
- **method** `public DoubleRangeJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, double default1, DoubleToDoubleFunction function)`
- **method** `public DoubleRangeJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, double default1, double default2)`
- **method** `public DoubleRangeJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, double default1, double default2, DoubleToDoubleFunction function)`
- **ctor** `for(int i = 0; i < thresholds.length; i++)`
- **method** `double get(double param1Double)`
- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `if(this.default1 == this.default2)`
- **method** `new IllegalStateException("Minimum value of range is not defined. Keyword: Min")`
- **method** `new IllegalStateException("Maximum value of range is not defined. Keyword: Max")`
- **method** `IDoubleRange load()`  
  _public_
- **method** `return loadThreshold()`
- **method** `IDoubleRange loadThreshold()`  
  _protected_
- **ctor** `Multiple(thresholds, values)`
- **ctor** `requireNonNull(function)`
- **ctor** `this(seed, dataFolder, json, 0.0D, d -> d)`
- **ctor** `this(seed, dataFolder, json, 0.0D, function)`
- **ctor** `this(seed, dataFolder, json, default1, default1, d -> d)`
- **ctor** `this(seed, dataFolder, json, default1, default1, function)`
- **ctor** `this(seed, dataFolder, json, default1, default2, d -> d)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_ARRAY_SIZE`  
  _final_
- `String ERROR_NO_MAX`  
  _final_
- `String ERROR_NO_MIN`  
  _final_
- `String KEY_MAX`  
  _final_
- `String KEY_MIN`  
  _final_
- `String KEY_THRESHOLDS`  
  _final_
- `String KEY_VALUES`  
  _final_

### interface `DoubleToDoubleFunction`

```java
static interface DoubleToDoubleFunction
```

#### Methods / Constructors

- **method** `double get(double param1Double)`

