# procedurallib/json/NoiseMaskConditionJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/NoiseMaskConditionJsonLoader.java`

## Types

### class `NoiseMaskConditionJsonLoader`

```java
public class NoiseMaskConditionJsonLoader extends SeedResource> /* */ extends JsonLoader<K, ICoordinateCondition> /* */
```

#### Fields

- `DefaultCoordinateCondition defaultCoordinateCondition`
- `boolean defaultValue`  
  _final_
- `String ERROR_THRESHOLD`  
  _final_
- `String KEY_THRESHOLD`  
  _final_
- `NoiseProperty noise`
- `NoiseMaskCondition noiseMaskCondition`
- `IDoubleCondition threshold`

#### Methods / Constructors

- **method** `new IllegalStateException("Could not find threshold data in noise mask. Keyword: Threshold")`
- **method** `ICoordinateCondition load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **method** `new NoiseMaskCondition(noise, threshold)`
- **method** `public NoiseMaskConditionJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json)`
- **method** `public NoiseMaskConditionJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, boolean defaultValue)`
- **ctor** `this(seed, dataFolder, json, true)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_THRESHOLD`  
  _final_
- `String KEY_THRESHOLD`  
  _final_

