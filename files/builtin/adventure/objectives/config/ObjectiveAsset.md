# builtin/adventure/objectives/config/ObjectiveAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/ObjectiveAsset.java`

## Types

### class `ObjectiveAsset`

```java
public class ObjectiveAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, ObjectiveAsset>> /* */
```

#### Fields

- `ObjectiveAsset>> ASSET_STORE`
- `return ASSET_STORE`
- `String category`  
  _protected_
- `ObjectiveAsset> CODEC`
- `ObjectiveCompletionAsset[] completionHandlers`  
  _protected_
- `AssetExtraInfo.Data extraData`  
  _protected_
- `return false`
- `return false`
- `String id`  
  _protected_
- `String objectiveDescriptionKey`  
  _protected_
- `String objectiveTitleKey`  
  _protected_
- `boolean removeOnItemDrop`  
  _protected_
- `TaskSet[] taskSets`  
  _protected_
- `return true`
- `return true`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(TaskSet taskSet : this.taskSets)`
- **ctor** `for(TaskSet taskSet : this.taskSets)`
- **ctor** `format("server.objectives.{0}.title", new Object[] { objectiveAsset.id })`
- **ctor** `format("server.objectives.{0}.desc", new Object[] { objectiveAsset.id })`
- **method** `ObjectiveAsset> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ObjectiveAsset>> getAssetStore()`
- **ctor** `getAssetStore(ObjectiveAsset.class)`
- **method** `String getCategory()`  
  _public_
- **method** `ObjectiveCompletionAsset[] getCompletionHandlers()`  
  _public_
- **method** `String getDescriptionKey()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `String getObjectiveDescriptionKey()`  
  _public_
- **method** `String getObjectiveTitleKey()`  
  _public_
- **method** `TaskSet[] getTaskSets()`  
  _public_
- **method** `String getTitleKey()`  
  _public_
- **method** `boolean isRemoveOnItemDrop()`  
  _public_
- **method** `boolean isValidForMarker()`  
  _public_
- **method** `boolean isValidForPlayer()`  
  _public_
- **method** `public ObjectiveAsset(String id, String category, TaskSet[] taskSets, ObjectiveCompletionAsset[] completionHandlers, String objectiveTitleKey, String objectiveDescriptionKey, boolean removeOnItemDrop)`
- **method** `protected ObjectiveAsset()`
- **method** `String toString()`  
  _public_

