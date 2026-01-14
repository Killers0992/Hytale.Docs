# server/worldgen/loader/climate/UniqueClimateJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/climate/UniqueClimateJsonLoader.java`

## Types

### class `UniqueClimateJsonLoader`

```java
public class UniqueClimateJsonLoader extends SeedResource> /* */ extends JsonLoader<K, UniqueClimateGenerator.Entry> /* */
```

#### Fields

- `Integer DEFAULT_OFFSET`  
  _final_
- `Integer DEFAULT_RADIUS`  
  _final_
- `Integer DEFAULT_SEARCH_MIN_RADIUS`  
  _final_
- `Integer DEFAULT_SEARCH_RADIUS`  
  _final_
- `String KEY_COLOR`  
  _final_
- `String KEY_DISTANCE`  
  _final_
- `String KEY_MIN_DISTANCE`  
  _final_
- `String KEY_ORIGIN_X`  
  _final_
- `String KEY_ORIGIN_Y`  
  _final_
- `String KEY_PARENT`  
  _final_
- `String KEY_RADIUS`  
  _final_
- `String KEY_RULE`  
  _final_
- `String KEY_ZONE`  
  _final_
- `int x`
- `int y`

#### Methods / Constructors

- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **method** `UniqueClimateGenerator.Entry load()`  
  _public_
- **ctor** `load()`
- **method** `int loadColor()`  
  _protected_
- **method** `int loadDistance()`  
  _protected_
- **method** `int loadMinDistance()`  
  _protected_
- **method** `String loadName()`  
  _protected_
- **method** `Vector2i loadOrigin()`  
  _protected_
- **method** `String loadParent()`  
  _protected_
- **method** `int loadRadius()`  
  _protected_
- **method** `ClimateSearch.Rule loadRule()`  
  _protected_
- **method** `return mustGetString("Name", null)`
- **method** `return mustGetString("Parent", "")`
- **ctor** `super(seed, dataFolder, json)`
- **method** `public UniqueClimateJsonLoader(SeedString<K> seed, Path dataFolder, @Nullable JsonElement json)`
- **ctor** `valueOf(8)`
- **ctor** `valueOf(8)`
- **ctor** `valueOf(5000)`
- **ctor** `valueOf(100)`
- **method** `new Vector2i(x, y)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `Integer DEFAULT_OFFSET`  
  _final_
- `Integer DEFAULT_RADIUS`  
  _final_
- `Integer DEFAULT_SEARCH_MIN_RADIUS`  
  _final_
- `Integer DEFAULT_SEARCH_RADIUS`  
  _final_
- `String KEY_COLOR`  
  _final_
- `String KEY_DISTANCE`  
  _final_
- `String KEY_MIN_DISTANCE`  
  _final_
- `String KEY_ORIGIN_X`  
  _final_
- `String KEY_ORIGIN_Y`  
  _final_
- `String KEY_PARENT`  
  _final_
- `String KEY_RADIUS`  
  _final_
- `String KEY_RULE`  
  _final_
- `String KEY_ZONE`  
  _final_

#### Methods / Constructors

- **ctor** `valueOf(8)`
- **ctor** `valueOf(8)`
- **ctor** `valueOf(5000)`
- **ctor** `valueOf(100)`

