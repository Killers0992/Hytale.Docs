# server/worldgen/loader/climate/ClimateGridJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/climate/ClimateGridJsonLoader.java`

## Types

### class `ClimateGridJsonLoader`

```java
public class ClimateGridJsonLoader extends SeedResource> /* */
```

#### Fields

- `ConstantCellJitter biomeJitter`
- `ClimateNoise.Grid DEFAULT_GRID`  
  _final_
- `Double DEFAULT_JITTER`  
  _final_
- `Double DEFAULT_SCALE`  
  _final_
- `double jitter`
- `String KEY_JITTER`  
  _final_
- `String KEY_SCALE`  
  _final_
- `String KEY_SEED`  
  _final_
- `SeedString<?> overwritten`
- `PointEvaluator pointEvaluator`
- `int seedVal`
- `return seedVal`

#### Methods / Constructors

- **method** `public ClimateGridJsonLoader(SeedString<K> seed, Path dataFolder, @Nullable JsonElement json)`
- **method** `new ConstantCellJitter(jitter, jitter, jitter)`
- **ctor** `doubleValue()`
- **ctor** `doubleValue()`
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **ctor** `if(this.json == null)`
- **method** `ClimateNoise.Grid load()`  
  _public_
- **method** `PointEvaluator loadEvaluator()`  
  _protected_
- **method** `double loadScale()`  
  _protected_
- **method** `int loadSeed()`  
  _protected_
- **ctor** `super(seed, dataFolder, json)`
- **ctor** `valueOf(1.0D)`
- **ctor** `valueOf(0.8D)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `ClimateNoise.Grid DEFAULT_GRID`  
  _final_
- `Double DEFAULT_JITTER`  
  _final_
- `Double DEFAULT_SCALE`  
  _final_
- `String KEY_JITTER`  
  _final_
- `String KEY_SCALE`  
  _final_
- `String KEY_SEED`  
  _final_

#### Methods / Constructors

- **ctor** `valueOf(1.0D)`
- **ctor** `valueOf(0.8D)`

