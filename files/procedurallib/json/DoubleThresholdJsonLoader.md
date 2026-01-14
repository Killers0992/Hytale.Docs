# procedurallib/json/DoubleThresholdJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/DoubleThresholdJsonLoader.java`

## Types

### class `DoubleThresholdJsonLoader`

```java
public class DoubleThresholdJsonLoader extends SeedResource> /* */ extends JsonLoader<K, IDoubleThreshold> /* */
```

#### Fields

- `boolean defaultValue`  
  _final_
- `DoubleThreshold.Single[] entries`
- `String ERROR_NO_ENTRY`  
  _final_
- `String ERROR_THRESHOLD_SIZE`  
  _final_
- `int i`
- `JsonArray jsonArray`
- `JsonArray jsonArrayEntry`
- `double value`

#### Methods / Constructors

- **method** `public DoubleThresholdJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json)`
- **method** `public DoubleThresholdJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, boolean defaultValue)`
- **ctor** `for(int i = 0; i < entries.length; i++)`
- **ctor** `getAsDouble()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **method** `new IllegalArgumentException("Threshold array must contain at least one entry!")`
- **method** `new IllegalArgumentException("Threshold array entries must have 2 numbers for lower/upper limit!")`
- **method** `new IllegalArgumentException("Threshold array entries must have 2 numbers for lower/upper limit!")`
- **method** `IDoubleThreshold load()`  
  _public_
- **ctor** `Multiple(entries)`
- **ctor** `Single(0.0D, value)`
- **ctor** `this(seed, dataFolder, json, true)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_NO_ENTRY`  
  _final_
- `String ERROR_THRESHOLD_SIZE`  
  _final_

