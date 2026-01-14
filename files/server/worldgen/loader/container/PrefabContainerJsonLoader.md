# server/worldgen/loader/container/PrefabContainerJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/PrefabContainerJsonLoader.java`

## Types

### class `PrefabContainerJsonLoader`

```java
public class PrefabContainerJsonLoader extends JsonLoader<SeedStringResource, PrefabContainer> /* */
```

#### Fields

- `FileLoadingContext context`  
  _final_
- `FileLoadingContext context`  
  _final_
- `PrefabContainer.PrefabContainerEntry[] entries`
- `return entries`
- `JsonArray entryArray`
- `int environment`
- `return environment`
- `String environmentId`
- `String ERROR_ENTRY_NO_PATTERN`  
  _final_
- `String ERROR_FAIL_ENTRY`  
  _final_
- `String ERROR_LOADING_ENVIRONMENT`  
  _final_
- `int i`
- `String KEY_ENTRIES`  
  _final_
- `String KEY_ENTRY_PATTERN`  
  _final_
- `String KEY_ENTRY_PREFAB`  
  _final_
- `String KEY_ENTRY_WEIGHT`  
  _final_
- `String KEY_ENVIRONMENT`  
  _final_
- `PrefabPatternGenerator prefabPatternGenerator`
- `IWeightedMap<WorldGenPrefabSupplier> prefabs`

#### Methods / Constructors

- **ctor** `catch(Throwable e)`
- **ctor** `for(int i = 0; i < entries.length; i++)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getIndex(environmentId)`
- **method** `new IllegalArgumentException("Could not find prefab pattern. Keyword: Pattern")`
- **method** `PrefabContainer load()`  
  _public_
- **ctor** `load()`
- **method** `PrefabContainer.PrefabContainerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **method** `PrefabContainer.PrefabContainerEntry[] loadEntries()`  
  _protected_
- **method** `int loadEnvironment()`  
  _protected_
- **method** `public PrefabContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, FileLoadingContext context)`
- **method** `public PrefabContainerJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, FileLoadingContext context)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_ENTRY_NO_PATTERN`  
  _final_
- `String ERROR_FAIL_ENTRY`  
  _final_
- `String ERROR_LOADING_ENVIRONMENT`  
  _final_
- `String KEY_ENTRIES`  
  _final_
- `String KEY_ENTRY_PATTERN`  
  _final_
- `String KEY_ENTRY_PREFAB`  
  _final_
- `String KEY_ENTRY_WEIGHT`  
  _final_
- `String KEY_ENVIRONMENT`  
  _final_

### class `PrefabContainerEntryJsonLoader`

```java
static class PrefabContainerEntryJsonLoader extends JsonLoader<SeedStringResource, PrefabContainer.PrefabContainerEntry> /* */
```

#### Fields

- `FileLoadingContext context`  
  _final_
- `int environment`
- `return environment`
- `String environmentId`
- `PrefabPatternGenerator prefabPatternGenerator`
- `IWeightedMap<WorldGenPrefabSupplier> prefabs`

#### Methods / Constructors

- **ctor** `getAsString()`
- **ctor** `getIndex(environmentId)`
- **method** `new IllegalArgumentException("Could not find prefab pattern. Keyword: Pattern")`
- **method** `PrefabContainer.PrefabContainerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **method** `int loadEnvironment()`  
  _protected_
- **method** `public PrefabContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, FileLoadingContext context)`

