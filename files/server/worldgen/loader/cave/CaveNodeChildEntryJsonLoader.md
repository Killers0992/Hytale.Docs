# server/worldgen/loader/cave/CaveNodeChildEntryJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/CaveNodeChildEntryJsonLoader.java`

## Types

### class `CaveNodeChildEntryJsonLoader`

```java
public class CaveNodeChildEntryJsonLoader extends JsonLoader<SeedStringResource, CaveNodeType.CaveNodeChildEntry> /* */
```

#### Fields

- `Vector3d anchor`
- `return anchor`
- `JsonArray array`
- `WeightedMap.Builder<CaveNodeType> builder`
- `CaveNodeType caveNodeType`
- `CaveNodeType caveNodeType`
- `String caveNodeTypeName`
- `double chance`
- `return chance`
- `CaveYawMode combiner`
- `return combiner`
- `DoubleRange.Constant constant`
- `> current`
- `> current`
- `String ERROR_ENTRY_WEIGHT_SIZE`  
  _final_
- `String ERROR_NO_NODES`  
  _final_
- `String ERROR_WEIGHTS_ARRAY`  
  _final_
- `int i`
- `int i`
- `IDoubleRange iDoubleRange`
- `return iDoubleRange`
- `String KEY_ANCHOR`  
  _final_
- `String KEY_CHANCE`  
  _final_
- `String KEY_CHILDREN_LIMIT`  
  _final_
- `String KEY_NODE`  
  _final_
- `String KEY_OFFSET`  
  _final_
- `String KEY_PITCH_ADD`  
  _final_
- `String KEY_PITCH_SET`  
  _final_
- `String KEY_REPEAT`  
  _final_
- `String KEY_ROTATION`  
  _final_
- `String KEY_WEIGHTS`  
  _final_
- `String KEY_YAW_ADD`  
  _final_
- `String KEY_YAW_MODE`  
  _final_
- `String KEY_YAW_SET`  
  _final_
- `JsonElement nodeElement`
- `JsonElement nodeEntryElement`
- `return null`
- `Vector3d offset`
- `return offset`
- `IFloatRange pitchAdd`
- `IFloatRange pitchAdd`
- `return pitchAdd`
- `IFloatRange pitchSet`
- `IFloatRange pitchSet`
- `return pitchSet`
- `JsonArray rotationArray`
- `JsonElement rotationElement`
- `PrefabRotation[] rotations`
- `return rotations`
- `CaveNodeTypeStorage storage`  
  _final_
- `return vector`
- `double weight`
- `JsonElement weightsElement`
- `IFloatRange yawAdd`
- `IFloatRange yawAdd`
- `return yawAdd`
- `IFloatRange yawSet`
- `IFloatRange yawSet`
- `return yawSet`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CaveNodeChildEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, CaveNodeTypeStorage storage)`
- **ctor** `for(int i = 0; i < nodeArray.size()`
- **ctor** `for(int i = 0; i < rotations.length; i++)`
- **ctor** `get("Node")`
- **ctor** `get("Weights")`
- **ctor** `get(i)`
- **ctor** `get("Rotation")`
- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getOrLoadCaveNodeType(caveNodeTypeName)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `if(yawAdd != null)`
- **ctor** `if(yawSet != null)`
- **ctor** `if(pitchAdd != null)`
- **ctor** `if(pitchSet != null)`
- **method** `new IllegalArgumentException("'Weights' must be an array if set")`
- **method** `new IllegalArgumentException("Weight array size is different from node name array.")`
- **method** `new IllegalArgumentException("There are no valid nodes in this child entry!")`
- **method** `CaveNodeType.CaveNodeChildEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `Vector3d loadAnchor()`  
  _protected_
- **ctor** `loadCaveNodeType(nodeEntryElement)`
- **ctor** `loadCaveNodeType(nodeElement)`
- **method** `CaveNodeType loadCaveNodeType(@Nonnull JsonElement element)`  
  _protected_
- **method** `double loadChance()`  
  _protected_
- **method** `IDoubleRange loadChildrenLimit()`  
  _protected_
- **method** `IWeightedMap<CaveNodeType> loadNodes()`  
  _protected_
- **method** `Vector3d loadOffset()`  
  _protected_
- **ctor** `loadPitchAdd()`
- **method** `IFloatRange loadPitchAdd()`  
  _protected_
- **method** `CaveNodeType.CaveNodeChildEntry.OrientationModifier loadPitchModifier()`  
  _protected_
- **ctor** `loadPitchSet()`
- **method** `IFloatRange loadPitchSet()`  
  _protected_
- **method** `IDoubleRange loadRepeat()`  
  _protected_
- **method** `PrefabRotation[] loadRotations()`  
  _protected_
- **method** `Vector3d loadVector(@Nonnull Vector3d vector, @Nonnull JsonElement jsonElement)`  
  _protected_
- **ctor** `loadYawAdd()`
- **method** `IFloatRange loadYawAdd()`  
  _protected_
- **method** `CaveYawMode loadYawMode()`  
  _protected_
- **method** `CaveNodeType.CaveNodeChildEntry.OrientationModifier loadYawModifier()`  
  _protected_
- **ctor** `loadYawSet()`
- **method** `IFloatRange loadYawSet()`  
  _protected_
- **ctor** `put(caveNodeType, weight)`
- **ctor** `put(caveNodeType, 1.0D)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_ENTRY_WEIGHT_SIZE`  
  _final_
- `String ERROR_NO_NODES`  
  _final_
- `String ERROR_WEIGHTS_ARRAY`  
  _final_
- `String KEY_ANCHOR`  
  _final_
- `String KEY_CHANCE`  
  _final_
- `String KEY_CHILDREN_LIMIT`  
  _final_
- `String KEY_NODE`  
  _final_
- `String KEY_OFFSET`  
  _final_
- `String KEY_PITCH_ADD`  
  _final_
- `String KEY_PITCH_SET`  
  _final_
- `String KEY_REPEAT`  
  _final_
- `String KEY_ROTATION`  
  _final_
- `String KEY_WEIGHTS`  
  _final_
- `String KEY_YAW_ADD`  
  _final_
- `String KEY_YAW_MODE`  
  _final_
- `String KEY_YAW_SET`  
  _final_

