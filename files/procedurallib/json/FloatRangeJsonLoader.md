# procedurallib/json/FloatRangeJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/FloatRangeJsonLoader.java`

## Types

### class `FloatRangeJsonLoader`

```java
public class FloatRangeJsonLoader extends SeedResource> /* */ extends JsonLoader<K, IFloatRange> /* */
```

#### Fields

- `JsonArray array`
- `float default1`  
  _final_
- `float default2`  
  _final_
- `String ERROR_ARRAY_SIZE`  
  _final_
- `String ERROR_NO_MAX`  
  _final_
- `String ERROR_NO_MIN`  
  _final_
- `FloatToFloatFunction function`  
  _final_
- `String KEY_MAX`  
  _final_
- `String KEY_MIN`  
  _final_
- `float max`
- `float min`

#### Methods / Constructors

- **method** `public FloatRangeJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json)`
- **method** `public FloatRangeJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, FloatToFloatFunction function)`
- **method** `public FloatRangeJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, float default1)`
- **method** `public FloatRangeJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, float default1, FloatToFloatFunction function)`
- **method** `public FloatRangeJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, float default1, float default2)`
- **method** `public FloatRangeJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, float default1, float default2, FloatToFloatFunction function)`
- **method** `float get(float param1Float)`
- **ctor** `getAsFloat()`
- **ctor** `getAsFloat()`
- **ctor** `getAsJsonArray()`
- **ctor** `if(this.default1 == this.default2)`
- **method** `new IllegalStateException("Minimum value of range is not defined. Keyword: Min")`
- **method** `new IllegalStateException("Maximum value of range is not defined. Keyword: Max")`
- **method** `IFloatRange load()`  
  _public_
- **ctor** `requireNonNull(function)`
- **ctor** `this(seed, dataFolder, json, 0.0F, d -> d)`
- **ctor** `this(seed, dataFolder, json, 0.0F, function)`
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

### interface `FloatToFloatFunction`

```java
static interface FloatToFloatFunction
```

#### Methods / Constructors

- **method** `float get(float param1Float)`

