# server/spawning/beacons/SpawnBeaconSystems$LegacyEntityAdded.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/beacons/SpawnBeaconSystems$LegacyEntityAdded.java`

## Types

### class `LegacyEntityAdded`

```java
public class LegacyEntityAdded extends RefSystem<EntityStore> /* */
```

#### Fields

- `int baseMaxTotalSpawns`
- `LegacySpawnBeaconEntity> componentType`
- `int currentScaledMaxTotalSpawns`
- `InitialBeaconDelay delay`
- `int index`
- `LegacySpawnBeaconEntity legacySpawnBeaconComponent`
- `ScaledXYResponseCurve maxSpawnScaleCurve`
- `FloodFillPositionSelector positionSelector`
- `String spawnConfigId`
- `BeaconSpawnController spawnController`
- `BeaconSpawnWrapper spawnWrapper`
- `World world`

#### Methods / Constructors

- **method** `new BeaconSpawnController(world, ref)`
- **method** `new FloodFillPositionSelector(world, spawnWrapper)`
- **ctor** `getBaseMaxTotalSpawns()`
- **ctor** `getComponent(ref, this.componentType)`
- **ctor** `getIndex(spawnConfigId)`
- **ctor** `getMaxSpawnsScalingCurve()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSpawnConfigId()`
- **ctor** `getSpawnWrapper()`
- **ctor** `getWorld()`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `if(spawnWrapper != null)`
- **ctor** `if(reason == AddReason.LOAD)`
- **method** `new InitialBeaconDelay()`
- **ctor** `initialise(spawnWrapper)`
- **method** `public LegacyEntityAdded(ComponentType<EntityStore, LegacySpawnBeaconEntity> componentType)`
- **ctor** `log("Beacon %s removed due to missing spawn beacon type: %s", ref, spawnConfigId)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `setCurrentScaledMaxTotalSpawns(currentScaledMaxTotalSpawns)`
- **ctor** `setLoadTimeSpawnDelay(15.0D)`
- **ctor** `setSpawnController(spawnController)`

