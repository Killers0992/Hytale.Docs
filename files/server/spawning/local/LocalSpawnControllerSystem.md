# server/spawning/local/LocalSpawnControllerSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/local/LocalSpawnControllerSystem.java`

## Types

### class `LocalSpawnControllerSystem`

```java
public class LocalSpawnControllerSystem extends TickingSystem<EntityStore> /* */
```

#### Fields

- `Object2ByteOpenHashMap<LightType> averageLightValues`
- `BeaconSpawnWrapper beacon`
- `LegacySpawnBeaconEntity> beaconEntityPair`
- `Ref<EntityStore> beaconRef`
- `EntityStore>> beaconSpatialComponent`
- `BlockChunk blockChunk`
- `int blockId`
- `byte cachedValue`
- `return cachedValue`
- `WorldChunk chunk`
- `Archetype<EntityStore> controllerArchetype`  
  _final_
- `List<Ref<EntityStore>> controllers`
- `int counted`
- `double distSquared`
- `int environmentIndex`
- `LegacySpawnBeaconEntity existingBeaconComponent`
- `int existingBeaconIndex`
- `int existingBeaconIndex`
- `Ref<EntityStore> existingBeaconReference`
- `ObjectList<Ref<EntityStore>> existingBeacons`
- `TransformComponent existingBeaconTransformComponent`
- `double existingY`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `BeaconSpawnWrapper firstBeacon`
- `int[] firstRange`
- `int highestY`
- `int i`
- `int index`
- `int index`
- `int j`
- `int k`
- `continue label101`
- `continue label101`
- `double largestDistance`
- `double largestDistanceSquared`
- `int LIGHT_LEVEL_EVALUATION_RADIUS`  
  _final_
- `LightRangePredicate lightRangePredicate`
- `byte lightValue`
- `byte lightValue`
- `byte lightValue`
- `byte lightValue`
- `byte lightValue`
- `byte lightValue`
- `LocalSpawnBeacon> localSpawnBeaconComponentType`
- `LocalSpawnState localSpawnState`
- `LocalSpawnState> localSpawnStateResourceType`
- `int lowestY`
- `int maxY`
- `int minY`
- `LegacySpawnBeaconEntity pending`
- `Vector3d pendingPosition`
- `Ref<EntityStore> pendingReference`
- `List<LegacySpawnBeaconEntity> pendingSpawns`
- `TransformComponent pendingTransformComponent`
- `double pendingY`
- `PlayerRef playerRefComponent`
- `Vector3d position`
- `BeaconSpawnWrapper possibleBeacon`
- `List<BeaconSpawnWrapper> possibleBeacons`
- `double radius`
- `Ref<EntityStore> reference`
- `double RUN_FREQUENCY_SECONDS`  
  _final_
- `EntityStore> spatialResource`
- `LegacySpawnBeaconEntity> spawnBeaconComponentType`
- `LocalSpawnController spawnControllerComponent`
- `LocalSpawnController spawnControllerComponent`
- `LocalSpawnController> spawnControllerComponentType`
- `double sunlightFactor`
- `int total`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentype`
- `return true`
- `WeatherTracker weatherTrackerComponent`
- `WeatherTracker> weatherTrackerComponentType`
- `World world`
- `WorldTimeResource worldTimeResource`
- `double xDiff`
- `int xOffset`
- `int xPos`
- `int y`
- `int yDistance`
- `int yOffset`
- `int yPos`
- `int[] yRange`
- `double zDiff`
- `int zOffset`
- `int zPos`

#### Methods / Constructors

- **ctor** `abs(highestY)`
- **ctor** `apply(xOffset, yOffset, zOffset, blockChunk, sunlightFactor)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `ensureComponent(beaconRef, this.localSpawnBeaconComponentType)`
- **ctor** `first()`
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **ctor** `for(int index = 0; index < controllers.size()`
- **ctor** `for(int i = 1; i < possibleBeacons.size()`
- **ctor** `for(j = 0; j < possibleBeacons.size()`
- **ctor** `for(k = 0; k < existingBeacons.size()`
- **ctor** `for(k = 0; k < pendingSpawns.size()`
- **ctor** `for(int xOffset = x - 4; xOffset < x + 4; xOffset++)`
- **ctor** `for(int zOffset = z - 4; zOffset < z + 4; zOffset++)`
- **ctor** `for(int yOffset = y; yOffset < y + 4; yOffset++)`
- **ctor** `get(index)`
- **ctor** `get(i)`
- **ctor** `get(j)`
- **ctor** `get(k)`
- **ctor** `get(k)`
- **ctor** `getBeaconRadius()`
- **ctor** `getBeaconRadius()`
- **ctor** `getBeaconSpawnsForEnvironment(environmentIndex)`
- **ctor** `getBlock(xOffset, yOffset, zOffset)`
- **ctor** `getBlockChunk()`
- **ctor** `getByte(lightType)`
- **method** `byte getCachedAverageLightValue(LightType lightType, @Nonnull World world, int x, int y, int z, double sunlightFactor, @Nonnull TriIntObjectDoubleToByteFunction<BlockChunk> valueCalculator, @Nonnull Object2ByteMap<LightType> averageValues)`  
  _static_
- **ctor** `getComponent(index, this.spawnControllerComponentType)`
- **ctor** `getComponent(reference, this.spawnControllerComponentType)`
- **ctor** `getComponent(reference, this.transformComponentype)`
- **ctor** `getComponent(reference, this.weatherTrackerComponentType)`
- **ctor** `getComponent(existingBeaconReference, this.spawnBeaconComponentType)`
- **ctor** `getComponent(existingBeaconReference, this.transformComponentype)`
- **ctor** `getEnvironmentId()`
- **ctor** `getFirst()`
- **ctor** `getLightRangePredicate()`
- **ctor** `getLocalControllerList()`
- **ctor** `getLocalPendingSpawns()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getReference()`
- **ctor** `getResource(this.localSpawnStateResourceType)`
- **ctor** `getResource(this.beaconSpatialComponent)`
- **ctor** `getSpawnIndex()`
- **ctor** `getSpawnIndex()`
- **ctor** `getSunlightFactor()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getWorld()`
- **ctor** `getY()`
- **ctor** `getY()`
- **ctor** `getYRange()`
- **ctor** `getYRange()`
- **ctor** `if(existingY <= maxY && existingY >= minY)`
- **ctor** `if(pendingY <= maxY && pendingY >= minY)`
- **ctor** `if(distSquared <= largestDistanceSquared)`
- **ctor** `if(cachedValue < 0)`
- **ctor** `if(chunk != null)`
- **method** `public LocalSpawnControllerSystem(ComponentType<EntityStore, LocalSpawnController> spawnControllerComponentType, ComponentType<EntityStore, TransformComponent> transformComponentype, ComponentType<EntityStore, WeatherTracker> weatherTrackerComponentType, ComponentType<EntityStore, LocalSpawnBeacon> localSpawnBeaconComponentType, ComponentType<EntityStore, LegacySpawnBeaconEntity> spawnBeaconComponentType, ResourceType<EntityStore, LocalSpawnState> localSpawnStateResourceType, ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> beaconSpatialComponent)`
- **ctor** `max(0, y - yDistance)`
- **ctor** `min(319, y + yDistance)`
- **method** `new Object2ByteOpenHashMap()`
- **ctor** `put(lightType, cachedValue)`
- **ctor** `setTimeToNextRunSeconds(5.0D)`
- **ctor** `setTimeToNextRunSeconds(5.0D)`
- **method** `boolean spawnLightLevelMatches(@Nonnull World world, int x, int y, int z, double sunlightFactor, @Nonnull BeaconSpawnWrapper wrapper, @Nonnull Object2ByteMap<LightType> averageValues)`  
  _static_
- **ctor** `testBlueLight(lightValue)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_

