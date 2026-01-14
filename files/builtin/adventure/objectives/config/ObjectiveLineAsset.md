# builtin/adventure/objectives/config/ObjectiveLineAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/ObjectiveLineAsset.java`

## Types

### class `ObjectiveLineAsset`

```java
public class ObjectiveLineAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, ObjectiveLineAsset>> /* */
```

#### Fields

- `ObjectiveLineAsset>> ASSET_STORE`
- `return ASSET_STORE`
- `String category`  
  _protected_
- `ObjectiveLineAsset> CODEC`
- `AssetExtraInfo.Data extraData`  
  _protected_
- `int i`
- `String id`  
  _protected_
- `String[] nextObjectiveLineIds`  
  _protected_
- `return null`
- `return null`
- `String objectiveDescriptionKey`  
  _protected_
- `String[] objectiveIds`  
  _protected_
- `String objectiveTitleKey`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(int i = 0; i < this.objectiveIds.length - 1; i++)`
- **ctor** `format("objectivelines.{0}.title", new Object[] { objectiveAsset.id })`
- **ctor** `format("objectivelines.{0}.desc", new Object[] { objectiveAsset.id })`
- **method** `ObjectiveLineAsset> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ObjectiveLineAsset>> getAssetStore()`
- **ctor** `getAssetStore(ObjectiveLineAsset.class)`
- **method** `String getCategory()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `String getNextObjectiveId(String currentObjectiveId)`  
  _public_
- **method** `String[] getNextObjectiveLineIds()`  
  _public_
- **method** `String getObjectiveDescriptionKey()`  
  _public_
- **method** `String[] getObjectiveIds()`  
  _public_
- **method** `String getObjectiveTitleKey()`  
  _public_
- **method** `public ObjectiveLineAsset(String id, String category, String[] objectiveIds, String objectiveTitleKey, String objectiveDescriptionKey, String[] nextObjectiveLineIds)`
- **method** `protected ObjectiveLineAsset()`
- **method** `String toString()`  
  _public_

