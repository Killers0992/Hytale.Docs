# builtin/adventure/objectives/config/ObjectiveLocationMarkerAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/ObjectiveLocationMarkerAsset.java`

## Types

### class `ObjectiveLocationMarkerAsset`

```java
public class ObjectiveLocationMarkerAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, ObjectiveLocationMarkerAsset>> /* */
```

#### Fields

- `ObjectiveLocationMarkerArea area`  
  _protected_
- `ObjectiveLocationMarkerAsset>> ASSET_STORE`
- `return ASSET_STORE`
- `ObjectiveLocationMarkerAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String[] environmentIds`  
  _protected_
- `int[] environmentIndexes`  
  _protected_
- `int i`
- `String id`  
  _protected_
- `int index`
- `String key`
- `ObjectiveTypeSetup objectiveTypeSetup`  
  _protected_
- `ObjectiveLocationTriggerCondition[] triggerConditions`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `afterDecode(objectiveLocationMarkerAsset -> { if (objectiveLocationMarkerAsset.environmentIds != null && objectiveLocationMarkerAsset.environmentIds.length > 0)`
- **ctor** `build()`
- **ctor** `for(int i = 0; i < objectiveLocationMarkerAsset.environmentIds.length; i++)`
- **method** `ObjectiveLocationMarkerArea getArea()`  
  _public_
- **method** `ObjectiveLocationMarkerAsset> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ObjectiveLocationMarkerAsset>> getAssetStore()`
- **ctor** `getAssetStore(ObjectiveLocationMarkerAsset.class)`
- **method** `String[] getEnvironmentIds()`  
  _public_
- **method** `int[] getEnvironmentIndexes()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(key)`
- **method** `ObjectiveTypeSetup getObjectiveTypeSetup()`  
  _public_
- **method** `ObjectiveLocationTriggerCondition[] getTriggerConditions()`  
  _public_
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **ctor** `sort(objectiveLocationMarkerAsset.environmentIndexes)`
- **method** `String toString()`  
  _public_

