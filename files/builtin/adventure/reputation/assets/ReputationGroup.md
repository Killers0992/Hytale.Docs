# builtin/adventure/reputation/assets/ReputationGroup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/reputation/assets/ReputationGroup.java`

## Types

### class `ReputationGroup`

```java
public class ReputationGroup implements JsonAssetWithMap<String, DefaultAssetMap<String, ReputationGroup>> /* */
```

#### Fields

- `ReputationGroup>> ASSET_STORE`
- `return ASSET_STORE`
- `ReputationGroup> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String id`  
  _protected_
- `int initialReputationValue`  
  _protected_
- `String[] npcGroups`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `ReputationGroup> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ReputationGroup>> getAssetStore()`
- **ctor** `getAssetStore(ReputationGroup.class)`
- **method** `String getId()`  
  _public_
- **method** `int getInitialReputationValue()`  
  _public_
- **method** `String[] getNpcGroups()`  
  _public_
- **method** `public ReputationGroup(String id, String[] npcGroups, int initialReputationValue)`
- **method** `protected ReputationGroup()`

