# server/spawning/assets/spawns/config/BeaconNPCSpawn.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/assets/spawns/config/BeaconNPCSpawn.java`

## Types

### class `BeaconNPCSpawn`

```java
public class BeaconNPCSpawn extends NPCSpawn /* */ implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, BeaconNPCSpawn>> /* */ implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, BeaconNPCSpawn>> /* */
```

#### Fields

- `BeaconNPCSpawn>> ASSET_STORE`
- `return ASSET_STORE`
- `double beaconRadius`  
  _protected_
- `Duration beaconVacantDespawnTime`  
  _protected_
- `BeaconNPCSpawn> CODEC`
- `int[] concurrentSpawnsRange`  
  _protected_
- `ScaledXYResponseCurve concurrentSpawnsScalingCurve`  
  _protected_
- `FloodFillPositionSelector.Debug debug`  
  _protected_
- `int[] DEFAULT_CONCURRENT_SPAWNS_RANGE`  
  _final_
- `Duration[] DEFAULT_RESPAWN_TIME_RANGE`  
  _final_
- `return DEFAULT_RESPAWN_TIME_RANGE`
- `int[] DEFAULT_Y_RANGE`  
  _final_
- `double[] initialSpawnDelay`  
  _protected_
- `int maxSpawnedNpcs`  
  _protected_
- `ScaledXYResponseCurve maxSpawnsScalingCurve`  
  _protected_
- `double minDistanceFromPlayer`  
  _protected_
- `String model`  
  _protected_
- `double npcIdleDespawnTimeSeconds`  
  _protected_
- `String npcSpawnState`  
  _protected_
- `String npcSpawnSubState`  
  _protected_
- `boolean overrideSpawnSuppressors`  
  _protected_
- `Duration[] spawnAfterGameTime`  
  _protected_
- `Duration[] spawnAfterRealTime`  
  _protected_
- `double spawnRadius`  
  _protected_
- `String spawnSuppression`  
  _protected_
- `double targetDistanceFromPlayer`  
  _protected_
- `String targetSlot`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `int[] yRange`  
  _protected_

#### Methods / Constructors

- **method** `public BeaconNPCSpawn(String id)`
- **method** `protected BeaconNPCSpawn()`
- **ctor** `build()`
- **method** `BeaconNPCSpawn> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `BeaconNPCSpawn>> getAssetStore()`
- **ctor** `getAssetStore(BeaconNPCSpawn.class)`
- **method** `double getBeaconRadius()`  
  _public_
- **method** `Duration getBeaconVacantDespawnTime()`  
  _public_
- **method** `int[] getConcurrentSpawnsRange()`  
  _public_
- **method** `ScaledXYResponseCurve getConcurrentSpawnsScalingCurve()`  
  _public_
- **method** `FloodFillPositionSelector.Debug getDebug()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `double[] getInitialSpawnDelay()`  
  _public_
- **method** `int getMaxSpawnedNpcs()`  
  _public_
- **method** `ScaledXYResponseCurve getMaxSpawnsScalingCurve()`  
  _public_
- **method** `double getMinDistanceFromPlayer()`  
  _public_
- **method** `String getModel()`  
  _public_
- **method** `double getNpcIdleDespawnTimeSeconds()`  
  _public_
- **method** `String getNpcSpawnState()`  
  _public_
- **method** `String getNpcSpawnSubState()`  
  _public_
- **method** `Duration[] getSpawnAfterGameTimeRange()`  
  _public_
- **method** `Duration[] getSpawnAfterRealTimeRange()`  
  _public_
- **method** `double getSpawnRadius()`  
  _public_
- **method** `String getSpawnSuppression()`  
  _public_
- **method** `double getTargetDistanceFromPlayer()`  
  _public_
- **method** `String getTargetSlot()`  
  _public_
- **method** `int[] getYRange()`  
  _public_
- **ctor** `if(this.spawnAfterGameTime == null)`
- **method** `boolean isOverrideSpawnSuppressors()`  
  _public_
- **method** `boolean isRespawnRealtime()`  
  _public_
- **ctor** `return(this.spawnAfterRealTime != null && this.spawnAfterGameTime == null)`
- **ctor** `super(id)`
- **method** `String toString()`  
  _public_

