# server/flock/config/FlockAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/config/FlockAsset.java`

## Types

### class `FlockAsset`

```java
abstract class FlockAsset implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, FlockAsset>> /* */
```

#### Fields

- `BuilderCodec<FlockAsset> ABSTRACT_CODEC`  
  _final_
- `FlockAsset>> ASSET_STORE`
- `return ASSET_STORE`
- `String[] blockedRoles`  
  _protected_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `FlockAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _protected_
- `int maxGrowSize`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `protected FlockAsset(String id)`
- **method** `protected FlockAsset()`
- **method** `FlockAsset> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `FlockAsset>> getAssetStore()`
- **ctor** `getAssetStore(FlockAsset.class)`
- **method** `String[] getBlockedRoles()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `int getMaxGrowSize()`  
  _public_
- **method** `int getMinFlockSize()`  
  _abstract_
- **method** `int pickFlockSize()`  
  _abstract_
- **ctor** `register(Priority.DEFAULT, "Default", RangeSizeFlockAsset.class, RangeSizeFlockAsset.CODEC)`
- **ctor** `register("Weighted", WeightedSizeFlockAsset.class, WeightedSizeFlockAsset.CODEC)`
- **method** `String toString()`  
  _public_

