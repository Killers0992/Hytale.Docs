# server/worldgen/loader/cave/CaveTypesJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/CaveTypesJsonLoader.java`

## Types

### class `CaveTypesJsonLoader`

```java
public class CaveTypesJsonLoader extends JsonLoader<SeedStringResource, CaveType[]> /* */
```

#### Fields

- `Path caveFolder`  
  _final_
- `JsonObject caveTypeObject`
- `CaveType[] caveTypes`
- `return caveTypes`
- `String ERROR_NOT_AN_ARRAY`  
  _final_
- `int i`
- `String KEY_NAME`  
  _final_
- `String name`
- `String SEED_CAVE_TYPE_SUFFIX`  
  _final_
- `JsonArray typesArray`
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **method** `public CaveTypesJsonLoader(SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, Path caveFolder, ZoneFileContext zoneContext)`
- **ctor** `for(int i = 0; i < typesArray.size()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsString()`
- **method** `new IllegalArgumentException("CaveTypes must be a JSON array.")`
- **method** `CaveType[] load()`  
  _public_
- **ctor** `load()`
- **method** `CaveType loadCaveType(String name, JsonElement json)`  
  _protected_
- **ctor** `loadName(caveTypeObject)`
- **method** `String loadName(@Nonnull JsonObject jsonObject)`  
  _protected_
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_NOT_AN_ARRAY`  
  _final_
- `String KEY_NAME`  
  _final_
- `String SEED_CAVE_TYPE_SUFFIX`  
  _final_

