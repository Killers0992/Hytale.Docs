# server/worldgen/loader/climate/ClimateGraphJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/climate/ClimateGraphJsonLoader.java`

## Types

### class `ClimateGraphJsonLoader`

```java
public class ClimateGraphJsonLoader extends SeedResource> /* */ extends JsonLoader<K, ClimateGraph> /* */
```

#### Fields

- `JsonElement climateJson`
- `ClimateType[] climates`
- `ClimateType[] climates`
- `return climates`
- `JsonArray climatesArr`
- `JsonArray DEFAULT_CLIMATES`  
  _final_
- `Double DEFAULT_FADE_DISTANCE`  
  _final_
- `String DEFAULT_FADE_MODE`  
  _final_
- `Double DEFAULT_FADE_RADIUS`  
  _final_
- `double fadeDistance`
- `ClimateGraph.FadeMode fadeMode`
- `String fadeMode`
- `double fadeRadius`
- `int i`
- `String KEY_CLIMATE`  
  _final_
- `String KEY_CLIMATES`  
  _final_
- `String KEY_FADE_DISTANCE`  
  _final_
- `String KEY_FADE_MODE`  
  _final_
- `String KEY_FADE_RADIUS`  
  _final_

#### Methods / Constructors

- **method** `new ClimateGraph(512, climates, fadeMode, fadeRadius, fadeDistance)`
- **method** `public ClimateGraphJsonLoader(SeedString<K> seed, Path dataFolder, JsonElement json)`
- **ctor** `doubleValue()`
- **ctor** `doubleValue()`
- **ctor** `for(int i = 0; i < climatesArr.size()`
- **ctor** `get(i)`
- **method** `new JsonArray()`
- **method** `ClimateGraph load()`  
  _public_
- **ctor** `load()`
- **ctor** `loadClimates()`
- **method** `ClimateType[] loadClimates()`  
  _protected_
- **ctor** `loadFadeDistance()`
- **method** `double loadFadeDistance()`  
  _protected_
- **ctor** `loadFadeMode()`
- **method** `ClimateGraph.FadeMode loadFadeMode()`  
  _protected_
- **ctor** `loadFadeRadius()`
- **method** `double loadFadeRadius()`  
  _protected_
- **ctor** `mustGetArray("Climates", Constants.DEFAULT_CLIMATES)`
- **ctor** `mustGetString("FadeMode", Constants.DEFAULT_FADE_MODE)`
- **ctor** `name()`
- **ctor** `super(seed, dataFolder, json)`
- **ctor** `valueOf(fadeMode)`
- **ctor** `valueOf(50.0D)`
- **ctor** `valueOf(100.0D)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `JsonArray DEFAULT_CLIMATES`  
  _final_
- `Double DEFAULT_FADE_DISTANCE`  
  _final_
- `String DEFAULT_FADE_MODE`  
  _final_
- `Double DEFAULT_FADE_RADIUS`  
  _final_
- `String KEY_CLIMATE`  
  _final_
- `String KEY_CLIMATES`  
  _final_
- `String KEY_FADE_DISTANCE`  
  _final_
- `String KEY_FADE_MODE`  
  _final_
- `String KEY_FADE_RADIUS`  
  _final_

#### Methods / Constructors

- **method** `new JsonArray()`
- **ctor** `name()`
- **ctor** `valueOf(50.0D)`
- **ctor** `valueOf(100.0D)`

