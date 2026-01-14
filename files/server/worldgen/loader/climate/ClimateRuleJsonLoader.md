# server/worldgen/loader/climate/ClimateRuleJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/climate/ClimateRuleJsonLoader.java`

## Types

### class `ClimateRuleJsonLoader`

```java
public class ClimateRuleJsonLoader extends SeedResource> /* */ extends JsonLoader<K, ClimateSearch.Rule> /* */
```

#### Fields

- `JsonObject json`
- `String KEY_RADIUS`  
  _final_
- `String KEY_TARGET`  
  _final_
- `String KEY_WEIGHT`  
  _final_
- `double radius`
- `double target`
- `double weight`

#### Methods / Constructors

- **method** `public ClimateRuleJsonLoader(SeedString<K> seed, Path dataFolder, @Nullable JsonElement json)`
- **ctor** `doubleValue()`
- **ctor** `doubleValue()`
- **ctor** `doubleValue()`
- **method** `ClimateSearch.Rule load()`  
  _public_
- **ctor** `loadRadius(json)`
- **method** `double loadRadius(@Nonnull JsonObject json)`  
  _static_
- **method** `ClimateSearch.Range loadRange(String key)`  
  _protected_
- **ctor** `loadTarget(json)`
- **method** `double loadTarget(@Nonnull JsonObject json)`  
  _static_
- **ctor** `loadWeight(json)`
- **method** `double loadWeight(@Nonnull JsonObject json)`  
  _static_
- **ctor** `mustGetObject(key, null)`
- **ctor** `Range(target, radius, weight)`
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String KEY_RADIUS`  
  _final_
- `String KEY_TARGET`  
  _final_
- `String KEY_WEIGHT`  
  _final_

