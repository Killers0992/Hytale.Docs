# server/worldgen/loader/cave/CavePrefabEntryJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/CavePrefabEntryJsonLoader.java`

## Types

### class `CavePrefabEntryJsonLoader`

```java
public class CavePrefabEntryJsonLoader extends JsonLoader<SeedStringResource, CavePrefabContainer.CavePrefabEntry> /* */
```

#### Fields

- `String KEY_CONFIG`  
  _final_
- `String KEY_PREFAB`  
  _final_
- `String KEY_WEIGHT`  
  _final_
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **method** `public CavePrefabEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, ZoneFileContext zoneContext)`
- **method** `CavePrefabContainer.CavePrefabEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **method** `CavePrefabContainer.CavePrefabEntry.CavePrefabConfig loadConfig()`  
  _protected_
- **method** `IWeightedMap<WorldGenPrefabSupplier> loadPrefabs()`  
  _protected_

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String KEY_CONFIG`  
  _final_
- `String KEY_PREFAB`  
  _final_
- `String KEY_WEIGHT`  
  _final_

