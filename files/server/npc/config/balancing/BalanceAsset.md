# server/npc/config/balancing/BalanceAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/config/balancing/BalanceAsset.java`

## Types

### class `BalanceAsset`

```java
public class BalanceAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, BalanceAsset>> /* */
```

#### Fields

- `BuilderCodec<BalanceAsset> ABSTRACT_CODEC`  
  _final_
- `BalanceAsset>> ASSET_STORE`
- `return ASSET_STORE`
- `BuilderCodec<BalanceAsset> BASE_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `BalanceAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String entityEffect`  
  _protected_
- `String id`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `BalanceAsset> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `BalanceAsset>> getAssetStore()`
- **ctor** `getAssetStore(BalanceAsset.class)`
- **method** `String getEntityEffect()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `register(Priority.DEFAULT, "Default", BalanceAsset.class, BASE_CODEC)`
- **method** `String toString()`  
  _public_

