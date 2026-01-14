# server/core/asset/type/portalworld/PortalType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/portalworld/PortalType.java`

## Types

### class `PortalType`

```java
public class PortalType implements JsonAssetWithMap<String, DefaultAssetMap<String, PortalType>> /* */
```

#### Fields

- `PortalType>> ASSET_STORE`
- `return ASSET_STORE`
- `PortalType> CODEC`
- `Set<String> cursedItems`  
  _private_
- `AssetExtraInfo.Data data`  
  _private_
- `PortalDescription description`  
  _private_
- `String gameplayConfig`  
  _private_
- `String id`  
  _private_
- `String instanceId`  
  _private_
- `PortalSpawn portalSpawn`  
  _private_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `boolean voidInvasionEnabled`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `emptySet()`
- **ctor** `getAsset(this.gameplayConfig)`
- **method** `PortalType> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `PortalType>> getAssetStore()`
- **ctor** `getAssetStore(PortalType.class)`
- **method** `Set<String> getCursedItems()`  
  _public_
- **method** `PortalDescription getDescription()`  
  _public_
- **method** `Message getDisplayName()`  
  _public_
- **ctor** `getDisplayName()`
- **method** `GameplayConfig getGameplayConfig()`  
  _public_
- **method** `String getGameplayConfigId()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `String getInstanceId()`  
  _public_
- **method** `PortalSpawn getPortalSpawn()`  
  _public_
- **method** `boolean isVoidInvasionEnabled()`  
  _public_

