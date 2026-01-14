# server/core/asset/type/buildertool/config/BlockTypeListAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/buildertool/config/BlockTypeListAsset.java`

## Types

### class `BlockTypeListAsset`

```java
public class BlockTypeListAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, BlockTypeListAsset>> /* */
```

#### Fields

- `BlockTypeListAsset>> ASSET_STORE`
- `return ASSET_STORE`
- `BlockPattern blockPattern`  
  _private_
- `HashSet<String> blockTypeKeys`  
  _final_
- `BlockTypeListAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `WeightedMap.Builder<String> weightedMapBuilder`

#### Methods / Constructors

- **ctor** `addAll(builder.blockTypeKeys, blockTypeKeys)`
- **ctor** `build()`
- **method** `BlockTypeListAsset> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `BlockTypeListAsset>> getAssetStore()`
- **ctor** `getAssetStore(BlockTypeListAsset.class)`
- **method** `BlockPattern getBlockPattern()`  
  _public_
- **method** `HashSet<String> getBlockTypeKeys()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `put(blockTypeKey, 1.0D)`

