# server/worldgen/loader/container/PrefabContainerJsonLoader$PrefabContainerEntryJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/PrefabContainerJsonLoader$PrefabContainerEntryJsonLoader.java`

## Types

### class `PrefabContainerEntryJsonLoader`

```java
public class PrefabContainerEntryJsonLoader extends JsonLoader<SeedStringResource, PrefabContainer.PrefabContainerEntry> /* */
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

