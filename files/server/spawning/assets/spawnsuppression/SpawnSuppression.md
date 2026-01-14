# server/spawning/assets/spawnsuppression/SpawnSuppression.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/assets/spawnsuppression/SpawnSuppression.java`

## Types

### class `SpawnSuppression`

```java
public class SpawnSuppression implements JsonAssetWithMap<String, IndexedAssetMap<String, SpawnSuppression>> /* */
```

#### Fields

- `SpawnSuppression>> ASSET_STORE`
- `return ASSET_STORE`
- `SpawnSuppression> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _protected_
- `NPCGroup> npcGroups`
- `double radius`  
  _protected_
- `IntOpenHashSet set`
- `int[] suppressedGroupIds`  
  _protected_
- `String[] suppressedGroups`  
  _protected_
- `boolean suppressSpawnMarkers`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `afterDecode(suppressor -> { if (suppressor.suppressedGroups != null && suppressor.suppressedGroups.length > 0)`
- **ctor** `build()`
- **ctor** `getAssetMap()`
- **method** `SpawnSuppression> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `SpawnSuppression>> getAssetStore()`
- **ctor** `getAssetStore(SpawnSuppression.class)`
- **method** `String getId()`  
  _public_
- **method** `double getRadius()`  
  _public_
- **method** `int[] getSuppressedGroupIds()`  
  _public_
- **method** `new IntOpenHashSet()`
- **method** `boolean isSuppressSpawnMarkers()`  
  _public_
- **method** `public SpawnSuppression(String id)`
- **method** `public SpawnSuppression(String id, double radius, String[] suppressedGroups, int[] suppressedGroupIds, boolean suppressSpawnMarkers)`
- **method** `protected SpawnSuppression()`
- **ctor** `toIntArray()`
- **method** `String toString()`  
  _public_

