# server/worldgen/loader/WorldGenPrefabLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/WorldGenPrefabLoader.java`

## Types

### class `WorldGenPrefabLoader`

```java
public class WorldGenPrefabLoader
```

#### Fields

- `WorldGenPrefabSupplier[]> cache`
- `String PREFAB_FOLDER`  
  _final_
- `PrefabLoader prefabLoader`  
  _final_
- `PrefabStoreRoot store`  
  _final_
- `Path storePath`
- `List<WorldGenPrefabSupplier> suppliers`

#### Methods / Constructors

- **method** `WorldGenPrefabSupplier[] get(String prefabName)`  
  _public_
- **ctor** `get(prefabName)`
- **method** `Path getRootFolder()`  
  _public_
- **ctor** `getRootFolder()`
- **method** `PrefabStoreRoot getStore()`  
  _public_
- **method** `new PrefabLoader(storePath)`
- **method** `void resolve(@Nonnull String prefabName, @Nonnull Consumer<Path> consumer)`  
  _private_
- **ctor** `resolvePrefabs(prefabName, consumer)`
- **ctor** `resolvePrefabStore(store, dataFolder)`
- **method** `new TimeoutCache(30L, TimeUnit.SECONDS, SneakyThrow.sneakyFunction(key -> { List<WorldGenPrefabSupplier> suppliers = new ArrayList<>()`
- **method** `public WorldGenPrefabLoader(@Nonnull PrefabStoreRoot store, @Nonnull Path dataFolder)`

