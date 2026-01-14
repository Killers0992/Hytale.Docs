# procedurallib/json/DoubleConditionJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/DoubleConditionJsonLoader.java`

## Types

### class `DoubleConditionJsonLoader`

```java
public class DoubleConditionJsonLoader extends SeedResource> /* */ extends JsonLoader<K, IDoubleCondition> /* */
```

#### Fields

- `Boolean defaultValue`  
  _final_
- `String ERROR_FAILED`  
  _final_
- `String ERROR_NO_DEFAULT`  
  _final_
- `double limit`

#### Methods / Constructors

- **method** `public DoubleConditionJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json)`
- **method** `public DoubleConditionJsonLoader(SeedString<K> seed, Path dataFolder, JsonElement json, Boolean defaultValue)`
- **ctor** `getAsDouble()`
- **method** `IDoubleCondition load()`  
  _public_
- **ctor** `requireNonNull(this.defaultValue, "Default value is not set and condition is not defined.")`
- **method** `new SingleDoubleCondition(limit)`
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_FAILED`  
  _final_
- `String ERROR_NO_DEFAULT`  
  _final_

