# server/worldgen/loader/cave/shape/PrefabCaveNodeShapeGeneratorJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/shape/PrefabCaveNodeShapeGeneratorJsonLoader.java`

## Types

### class `PrefabCaveNodeShapeGeneratorJsonLoader`

```java
public class PrefabCaveNodeShapeGeneratorJsonLoader extends CaveNodeShapeGeneratorJsonLoader /* */
```

#### Fields

- `BlockPlacementMask blockPlacementMask`
- `DefaultBlockMaskCondition defaultBlockMaskCondition`
- `String KEY_MASK`  
  _final_
- `String KEY_PREFAB`  
  _final_
- `WorldGenPrefabLoader loader`
- `JsonArray prefabArray`
- `JsonElement prefabElement`
- `List<WorldGenPrefabSupplier> prefabs`
- `return prefabs`
- `String prefabString`
- `String prefabString`

#### Methods / Constructors

- **ctor** `for(JsonElement prefabArrayElement : prefabArray)`
- **ctor** `get("Prefab")`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getLoader()`
- **method** `new IllegalArgumentException("Prefabs are empty! Key: Prefab")`
- **method** `PrefabCaveNodeShape.PrefabCaveNodeShapeGenerator load()`  
  _public_
- **ctor** `load()`
- **method** `BlockMaskCondition loadMask()`  
  _protected_
- **method** `List<WorldGenPrefabSupplier> loadPrefabs()`  
  _protected_
- **method** `public PrefabCaveNodeShapeGeneratorJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String KEY_MASK`  
  _final_
- `String KEY_PREFAB`  
  _final_

