# server/worldgen/loader/prefab/WeightedPrefabMapJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/prefab/WeightedPrefabMapJsonLoader.java`

## Types

### class `WeightedPrefabMapJsonLoader`

```java
public class WeightedPrefabMapJsonLoader extends JsonLoader<SeedStringResource, IWeightedMap<WorldGenPrefabSupplier>> /* */
```

#### Fields

- `WeightedMap.Builder<WorldGenPrefabSupplier> builder`
- `String ERROR_ENTRY_NO_PREFAB`  
  _final_
- `String ERROR_ENTRY_WEIGHT_SIZE`  
  _final_
- `String ERROR_NO_PREFABS`  
  _final_
- `int i`
- `JsonArray prefabArray`
- `JsonElement prefabArrayElement`
- `JsonElement prefabElement`
- `WorldGenPrefabLoader prefabLoader`
- `String prefabsKey`  
  _final_
- `String prefabString`
- `String prefabString`
- `WorldGenPrefabSupplier[] suppliers`
- `WorldGenPrefabSupplier[] suppliers`
- `double weight`
- `JsonArray weightArray`
- `String weightsKey`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(int i = 0; i < prefabArray.size()`
- **ctor** `get(this.prefabsKey)`
- **ctor** `get(i)`
- **ctor** `get(prefabString)`
- **ctor** `get(prefabString)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getLoader()`
- **method** `new IllegalArgumentException(this.prefabsKey)`
- **method** `new IllegalArgumentException("Weight array size is different from prefab name array.")`
- **method** `new IllegalArgumentException("Prefabs are defined but could not find a valid entry!")`
- **method** `IWeightedMap<WorldGenPrefabSupplier> load()`  
  _public_
- **ctor** `put(supplier, weight)`
- **ctor** `put(supplier, 1.0D)`
- **method** `public WeightedPrefabMapJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, String prefabsKey, String weightsKey)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_ENTRY_NO_PREFAB`  
  _final_
- `String ERROR_ENTRY_WEIGHT_SIZE`  
  _final_
- `String ERROR_NO_PREFABS`  
  _final_

