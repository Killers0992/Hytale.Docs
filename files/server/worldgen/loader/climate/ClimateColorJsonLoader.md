# server/worldgen/loader/climate/ClimateColorJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/climate/ClimateColorJsonLoader.java`

## Types

### class `ClimateColorJsonLoader`

```java
public class ClimateColorJsonLoader extends SeedResource> /* */ extends JsonLoader<K, ClimateColor> /* */
```

#### Fields

- `String color`
- `return defaultColor`
- `String KEY_COLOR`  
  _final_
- `String KEY_OCEAN`  
  _final_
- `String KEY_SHALLOW_OCEAN`  
  _final_
- `String KEY_SHORE`  
  _final_
- `ClimateColor parent`  
  _final_

#### Methods / Constructors

- **method** `public ClimateColorJsonLoader(SeedString<K> seed, Path dataFolder, @Nullable JsonElement json, @Nullable ClimateColor parent)`
- **ctor** `hexString(color)`
- **method** `ClimateColor load()`  
  _public_
- **method** `int loadColor(@Nonnull String key, int defaultColor)`  
  _protected_
- **ctor** `mustGetString(key, null)`
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String KEY_COLOR`  
  _final_
- `String KEY_OCEAN`  
  _final_
- `String KEY_SHALLOW_OCEAN`  
  _final_
- `String KEY_SHORE`  
  _final_

