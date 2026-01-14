# server/core/asset/type/gameplay/GameplayConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/gameplay/GameplayConfig.java`

## Types

### class `GameplayConfig`

```java
public class GameplayConfig implements JsonAssetWithMap<String, DefaultAssetMap<String, GameplayConfig>> /* */
```

#### Fields

- `GameplayConfig>> ASSET_STORE`
- `return ASSET_STORE`
- `CameraEffectsConfig cameraEffectsConfig`  
  _protected_
- `GameplayConfig> CODEC`
- `CombatConfig combatConfig`  
  _protected_
- `CraftingConfig craftingConfig`  
  _protected_
- `String creativePlaySoundSet`  
  _protected_
- `int creativePlaySoundSetIndex`  
  _transient_
- `AssetExtraInfo.Data data`  
  _protected_
- `DeathConfig deathConfig`  
  _protected_
- `GameplayConfig DEFAULT`  
  _final_
- `String DEFAULT_ID`  
  _final_
- `GatheringConfig gatheringConfig`  
  _protected_
- `String id`  
  _protected_
- `ItemDurabilityConfig itemDurabilityConfig`  
  _protected_
- `ItemEntityConfig itemEntityConfig`  
  _protected_
- `int maxEnvironmentalNPCSpawns`  
  _protected_
- `PlayerConfig playerConfig`  
  _protected_
- `MapKeyMapCodec<Object> PLUGIN_CODEC`  
  _final_
- `MapKeyMapCodec.TypeMap<Object> pluginConfig`  
  _protected_
- `RespawnConfig respawnConfig`  
  _protected_
- `boolean showItemPickupNotifications`  
  _protected_
- `SpawnConfig spawnConfig`  
  _protected_
- `MapKeyMapCodec.TypeMap<Object> temp`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `WorldConfig worldConfig`  
  _protected_
- `WorldMapConfig worldMapConfig`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new CameraEffectsConfig()`
- **method** `new CombatConfig()`
- **method** `new CraftingConfig()`
- **method** `new DeathConfig()`
- **ctor** `empty()`
- **method** `new GameplayConfig()`
- **method** `new GatheringConfig()`
- **method** `GameplayConfig> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `GameplayConfig>> getAssetStore()`
- **ctor** `getAssetStore(GameplayConfig.class)`
- **method** `CameraEffectsConfig getCameraEffectsConfig()`  
  _public_
- **method** `CombatConfig getCombatConfig()`  
  _public_
- **method** `CraftingConfig getCraftingConfig()`  
  _public_
- **method** `String getCreativePlaySoundSet()`  
  _public_
- **method** `int getCreativePlaySoundSetIndex()`  
  _public_
- **method** `DeathConfig getDeathConfig()`  
  _public_
- **method** `GatheringConfig getGatheringConfig()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(this.creativePlaySoundSet)`
- **method** `ItemDurabilityConfig getItemDurabilityConfig()`  
  _public_
- **method** `ItemEntityConfig getItemEntityConfig()`  
  _public_
- **method** `int getMaxEnvironmentalNPCSpawns()`  
  _public_
- **method** `PlayerConfig getPlayerConfig()`  
  _public_
- **method** `MapKeyMapCodec.TypeMap<Object> getPluginConfig()`  
  _public_
- **method** `RespawnConfig getRespawnConfig()`  
  _public_
- **method** `boolean getShowItemPickupNotifications()`  
  _public_
- **method** `SpawnConfig getSpawnConfig()`  
  _public_
- **method** `WorldConfig getWorldConfig()`  
  _public_
- **method** `WorldMapConfig getWorldMapConfig()`  
  _public_
- **ctor** `if(this.creativePlaySoundSet != null)`
- **method** `new ItemDurabilityConfig()`
- **method** `new ItemEntityConfig()`
- **method** `new MapKeyMapCodec(true)`
- **method** `new PlayerConfig()`
- **method** `void processConfig()`  
  _protected_
- **method** `new RespawnConfig()`
- **method** `new SpawnConfig()`
- **ctor** `TypeMap(PLUGIN_CODEC)`
- **method** `new WorldConfig()`
- **method** `new WorldMapConfig()`

