# server/worldgen/loader/container/UniquePrefabContainerJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/UniquePrefabContainerJsonLoader.java`

## Types

### class `UniquePrefabContainerJsonLoader`

```java
public class UniquePrefabContainerJsonLoader extends JsonLoader<SeedStringResource, UniquePrefabContainer> /* */
```

#### Fields

- `String category`
- `UniquePrefabGenerator[] EMPTY_GENERATORS`  
  _final_
- `UniquePrefabGenerator[] generators`
- `int i`
- `JsonArray jsonArray`
- `String KEY_CONFIG`  
  _final_
- `String KEY_ENTRIES`  
  _final_
- `String KEY_ENTRY_NAME`  
  _final_
- `String KEY_PREFAB`  
  _final_
- `String KEY_WEIGHTS`  
  _final_
- `String name`
- `return name`
- `String NO_NAME`  
  _final_
- `String SEED_INDEX_SUFFIX`  
  _final_
- `ZoneFileContext zoneContext`  
  _final_
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **ctor** `for(int i = 0; i < jsonArray.size()`
- **ctor** `get(category)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **method** `UniquePrefabContainer load()`  
  _public_
- **ctor** `load()`
- **method** `UniquePrefabGenerator load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **method** `PrefabCategory loadCategory()`  
  _protected_
- **method** `UniquePrefabConfiguration loadConfiguration()`  
  _public_
- **method** `String loadName()`  
  _public_
- **method** `IWeightedMap<WorldGenPrefabSupplier> loadPrefabs()`  
  _public_
- **ctor** `log("Could not find prefab category: %s, defaulting to None", category)`
- **ctor** `mustGetString("Category", "")`
- **method** `public UniquePrefabContainerJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, ZoneFileContext zoneContext)`
- **method** `public UniquePrefabGeneratorJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, ZoneFileContext zoneContext)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String KEY_CONFIG`  
  _final_
- `String KEY_ENTRIES`  
  _final_
- `String KEY_ENTRY_NAME`  
  _final_
- `String KEY_PREFAB`  
  _final_
- `String KEY_WEIGHTS`  
  _final_
- `String NO_NAME`  
  _final_
- `String SEED_INDEX_SUFFIX`  
  _final_

### class `UniquePrefabGeneratorJsonLoader`

```java
static class UniquePrefabGeneratorJsonLoader extends JsonLoader<SeedStringResource, UniquePrefabGenerator> /* */
```

#### Fields

- `String category`
- `String name`
- `return name`
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **ctor** `get(category)`
- **ctor** `getAsString()`
- **method** `UniquePrefabGenerator load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **method** `PrefabCategory loadCategory()`  
  _protected_
- **method** `UniquePrefabConfiguration loadConfiguration()`  
  _public_
- **method** `String loadName()`  
  _public_
- **method** `IWeightedMap<WorldGenPrefabSupplier> loadPrefabs()`  
  _public_
- **ctor** `log("Could not find prefab category: %s, defaulting to None", category)`
- **ctor** `mustGetString("Category", "")`
- **method** `public UniquePrefabGeneratorJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, ZoneFileContext zoneContext)`

