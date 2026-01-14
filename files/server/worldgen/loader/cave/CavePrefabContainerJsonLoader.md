# server/worldgen/loader/cave/CavePrefabContainerJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/CavePrefabContainerJsonLoader.java`

## Types

### class `CavePrefabContainerJsonLoader`

```java
public class CavePrefabContainerJsonLoader extends JsonLoader<SeedStringResource, CavePrefabContainer> /* */
```

#### Fields

- `JsonArray array`
- `CavePrefabContainer.CavePrefabEntry[] entries`
- `return entries`
- `String ERROR_NO_ENTRIES`  
  _final_
- `int i`
- `String KEY_ENTRIES`  
  _final_
- `String SEED_ENTRY_SUFFIX`  
  _final_
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **method** `public CavePrefabContainerJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, ZoneFileContext zoneContext)`
- **ctor** `for(int i = 0; i < entries.length; i++)`
- **ctor** `getAsJsonArray()`
- **method** `new IllegalArgumentException("Could not find entries in prefab container. Keyword: Entries")`
- **method** `CavePrefabContainer load()`  
  _public_
- **ctor** `load()`
- **method** `CavePrefabContainer.CavePrefabEntry[] loadEntries()`  
  _protected_

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_NO_ENTRIES`  
  _final_
- `String KEY_ENTRIES`  
  _final_
- `String SEED_ENTRY_SUFFIX`  
  _final_

