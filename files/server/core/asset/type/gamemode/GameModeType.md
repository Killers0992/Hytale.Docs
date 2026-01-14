# server/core/asset/type/gamemode/GameModeType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/gamemode/GameModeType.java`

## Types

### class `GameModeType`

```java
public class GameModeType implements JsonAssetWithMap<String, DefaultAssetMap<String, GameModeType>> /* */
```

#### Fields

- `GameModeType>> ASSET_STORE`
- `return ASSET_STORE`
- `GameModeType> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String id`  
  _protected_
- `String interactionsOnEnter`  
  _private_
- `String[] permissionGroups`  
  _private_
- `GameModeType type`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `GameModeType fromGameMode(@Nonnull GameMode gameMode)`  
  _static_
- **method** `GameModeType> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `GameModeType>> getAssetStore()`
- **ctor** `getAssetStore(GameModeType.class)`
- **method** `String getId()`  
  _public_
- **method** `String getInteractionsOnEnter()`  
  _public_
- **method** `String[] getPermissionGroups()`  
  _public_

