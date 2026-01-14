# server/worldgen/loader/climate/ClimateTypeJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/climate/ClimateTypeJsonLoader.java`

## Types

### class `ClimateTypeJsonLoader`

```java
public class ClimateTypeJsonLoader extends SeedResource> /* */ extends JsonLoader<K, ClimateType> /* */
```

#### Fields

- `JsonObject childJson`
- `ClimateType[] children`
- `ClimateType[] children`
- `return children`
- `JsonArray childrenArr`
- `ClimateColor color`
- `return color`
- `JsonArray DEFAULT_CHILDREN`  
  _final_
- `JsonArray DEFAULT_POINTS`  
  _final_
- `int i`
- `int i`
- `ClimateColor island`
- `String KEY_CHILDREN`  
  _final_
- `String KEY_ISLAND`  
  _final_
- `String KEY_NAME`  
  _final_
- `String KEY_POINTS`  
  _final_
- `String name`
- `ClimateType parent`  
  _final_
- `ClimatePoint[] points`
- `ClimatePoint[] points`
- `return points`
- `JsonArray pointsArr`

#### Methods / Constructors

- **ctor** `catch(Throwable t)`
- **method** `new ClimateType(name, color, island, points, children)`
- **method** `public ClimateTypeJsonLoader(SeedString<K> seed, Path dataFolder, JsonElement json, @Nullable ClimateType parent)`
- **ctor** `for(int i = 0; i < pointsArr.size()`
- **ctor** `for(int i = 0; i < childrenArr.size()`
- **ctor** `getAsJsonObject()`
- **method** `new JsonArray()`
- **method** `new JsonArray()`
- **method** `ClimateType load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `ClimateType[] loadChildren(ClimateType parent)`  
  _protected_
- **ctor** `loadClimatePoints()`
- **method** `ClimatePoint[] loadClimatePoints()`  
  _protected_
- **ctor** `loadIslandColor(color)`
- **method** `ClimateColor loadIslandColor(@Nonnull ClimateColor color)`  
  _protected_
- **ctor** `loadName()`
- **method** `String loadName()`  
  _protected_
- **method** `ClimatePoint loadPoint(int index, JsonElement pointsJson)`  
  _protected_
- **ctor** `mustGetArray("Points", Constants.DEFAULT_POINTS)`
- **ctor** `mustGetArray("Children", Constants.DEFAULT_CHILDREN)`
- **method** `return mustGetString("Name", null)`
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `JsonArray DEFAULT_CHILDREN`  
  _final_
- `JsonArray DEFAULT_POINTS`  
  _final_
- `String KEY_CHILDREN`  
  _final_
- `String KEY_ISLAND`  
  _final_
- `String KEY_NAME`  
  _final_
- `String KEY_POINTS`  
  _final_

#### Methods / Constructors

- **method** `new JsonArray()`
- **method** `new JsonArray()`

