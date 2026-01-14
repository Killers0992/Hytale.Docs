# server/spawning/assets/spawnmarker/config/SpawnMarker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/assets/spawnmarker/config/SpawnMarker.java`

## Types

### class `SpawnMarker`

```java
public class SpawnMarker implements JsonAssetWithMap<String, DefaultAssetMap<String, SpawnMarker>> /* */
```

#### Fields

- `SpawnMarker>> ASSET_STORE`
- `return ASSET_STORE`
- `SpawnMarker> CODEC`
- `BuilderCodec<SpawnConfiguration> CODEC`  
  _final_
- `IWeightedMap<SpawnConfiguration> configs`
- `AssetExtraInfo.Data data`  
  _private_
- `double deactivationDistance`  
  _protected_
- `double deactivationTime`  
  _protected_
- `SpawnConfiguration[] EMPTY_ARRAY`  
  _final_
- `double exclusionRadius`  
  _protected_
- `String flockDefinitionId`  
  _protected_
- `int flockDefinitionIndex`  
  _protected_
- `String id`  
  _protected_
- `int index`
- `int index`
- `boolean isRealtime`
- `boolean manualTrigger`  
  _protected_
- `double maxDropHeightSquared`  
  _protected_
- `String model`  
  _protected_
- `String npc`  
  _protected_
- `boolean realtimeRespawn`  
  _protected_
- `double realtimeRespawnTime`  
  _protected_
- `Duration spawnAfterGameTime`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `double weight`  
  _protected_
- `IWeightedMap<SpawnConfiguration> weightedConfigurations`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `SpawnMarker> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `SpawnMarker>> getAssetStore()`
- **ctor** `getAssetStore(SpawnMarker.class)`
- **method** `double getDeactivationDistance()`  
  _public_
- **method** `double getDeactivationTime()`  
  _public_
- **method** `double getExclusionRadius()`  
  _public_
- **method** `FlockAsset getFlockDefinition()`  
  _public_
- **method** `String getFlockDefinitionId()`  
  _public_
- **method** `int getFlockDefinitionIndex()`  
  _public_
- **ctor** `getFlockDefinitionIndex()`
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(this.flockDefinitionId)`
- **method** `double getMaxDropHeightSquared()`  
  _public_
- **method** `String getModel()`  
  _public_
- **method** `String getNpc()`  
  _public_
- **method** `double getRealtimeRespawnTime()`  
  _public_
- **method** `Duration getSpawnAfterGameTime()`  
  _public_
- **method** `double getWeight()`  
  _public_
- **ctor** `getWeightedConfigurations()`
- **method** `IWeightedMap<SpawnConfiguration> getWeightedConfigurations()`  
  _public_
- **ctor** `if(this.flockDefinitionIndex == Integer.MIN_VALUE && this.flockDefinitionId != null)`
- **method** `new IllegalArgumentException("Unknown key! " + this.flockDefinitionId)`
- **method** `boolean isManualTrigger()`  
  _public_
- **ctor** `isRealtimeRespawn()`
- **method** `boolean isRealtimeRespawn()`  
  _public_
- **method** `public SpawnConfiguration(String npc, double weight, double realtimeRespawnTime, Duration spawnAfterGameTime, String flockDefinitionId)`
- **method** `protected SpawnConfiguration()`

### class `SpawnConfiguration`

```java
static class SpawnConfiguration implements IWeightedElement /* */
```

#### Fields

- `BuilderCodec<SpawnConfiguration> CODEC`  
  _final_
- `SpawnConfiguration[] EMPTY_ARRAY`  
  _final_
- `String flockDefinitionId`  
  _protected_
- `int flockDefinitionIndex`  
  _protected_
- `int index`
- `int index`
- `String npc`  
  _protected_
- `double realtimeRespawnTime`  
  _protected_
- `Duration spawnAfterGameTime`  
  _protected_
- `double weight`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `FlockAsset getFlockDefinition()`  
  _public_
- **method** `String getFlockDefinitionId()`  
  _public_
- **method** `int getFlockDefinitionIndex()`  
  _public_
- **ctor** `getFlockDefinitionIndex()`
- **ctor** `getIndex(this.flockDefinitionId)`
- **method** `String getNpc()`  
  _public_
- **method** `double getRealtimeRespawnTime()`  
  _public_
- **method** `Duration getSpawnAfterGameTime()`  
  _public_
- **method** `double getWeight()`  
  _public_
- **ctor** `if(this.flockDefinitionIndex == Integer.MIN_VALUE && this.flockDefinitionId != null)`
- **method** `new IllegalArgumentException("Unknown key! " + this.flockDefinitionId)`
- **method** `public SpawnConfiguration(String npc, double weight, double realtimeRespawnTime, Duration spawnAfterGameTime, String flockDefinitionId)`
- **method** `protected SpawnConfiguration()`

