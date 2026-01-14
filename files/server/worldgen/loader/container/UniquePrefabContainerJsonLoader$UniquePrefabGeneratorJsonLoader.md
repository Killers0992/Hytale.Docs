# server/worldgen/loader/container/UniquePrefabContainerJsonLoader$UniquePrefabGeneratorJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/UniquePrefabContainerJsonLoader$UniquePrefabGeneratorJsonLoader.java`

## Types

### class `UniquePrefabGeneratorJsonLoader`

```java
public class UniquePrefabGeneratorJsonLoader extends JsonLoader<SeedStringResource, UniquePrefabGenerator> /* */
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

