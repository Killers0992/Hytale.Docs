# builtin/adventure/objectives/config/task/TreasureMapObjectiveTaskAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/task/TreasureMapObjectiveTaskAsset.java`

## Types

### class `TreasureMapObjectiveTaskAsset`

```java
public class TreasureMapObjectiveTaskAsset extends ObjectiveTaskAsset
```

#### Fields

- `String chestBlockTypeKey`  
  _protected_
- `ChestConfig[] chestConfigs`  
  _protected_
- `BuilderCodec<TreasureMapObjectiveTaskAsset> CODEC`  
  _final_
- `BuilderCodec<ChestConfig> CODEC`  
  _final_
- `String droplistId`  
  _protected_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `float maxRadius`  
  _protected_
- `float minRadius`  
  _protected_
- `int result`
- `return result`
- `ChestConfig that`
- `TreasureMapObjectiveTaskAsset treasureMapObjectiveTaskAsset`
- `return true`
- `WorldLocationProvider worldLocationProvider`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `String getChestBlockTypeKey()`  
  _public_
- **method** `ChestConfig[] getChestConfigs()`  
  _public_
- **method** `String getDroplistId()`  
  _public_
- **method** `float getMaxRadius()`  
  _public_
- **method** `float getMinRadius()`  
  _public_
- **method** `ObjectiveTaskAsset.TaskScope getTaskScope()`  
  _public_
- **method** `WorldLocationProvider getWorldLocationProvider()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(task instanceof TreasureMapObjectiveTaskAsset)`
- **method** `boolean matchesAsset0(ObjectiveTaskAsset task)`  
  _protected_
- **ctor** `super(descriptionId, taskConditions, mapMarkers)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **method** `public TreasureMapObjectiveTaskAsset(String descriptionId, TaskConditionAsset[] taskConditions, Vector3i[] mapMarkers, ChestConfig[] chestConfigs)`
- **method** `protected TreasureMapObjectiveTaskAsset()`

### class `ChestConfig`

```java
static class ChestConfig
```

#### Fields

- `String chestBlockTypeKey`  
  _protected_
- `BuilderCodec<ChestConfig> CODEC`  
  _final_
- `String droplistId`  
  _protected_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `float maxRadius`  
  _protected_
- `float minRadius`  
  _protected_
- `int result`
- `return result`
- `ChestConfig that`
- `return true`
- `WorldLocationProvider worldLocationProvider`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `String getChestBlockTypeKey()`  
  _public_
- **method** `String getDroplistId()`  
  _public_
- **method** `float getMaxRadius()`  
  _public_
- **method** `float getMinRadius()`  
  _public_
- **method** `WorldLocationProvider getWorldLocationProvider()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `String toString()`  
  _public_

