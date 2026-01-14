# builtin/adventure/npcobjectives/task/KillSpawnBeaconObjectiveTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/npcobjectives/task/KillSpawnBeaconObjectiveTask.java`

## Types

### class `KillSpawnBeaconObjectiveTask`

```java
public class KillSpawnBeaconObjectiveTask extends KillObjectiveTask
```

#### Fields

- `BuilderCodec<KillSpawnBeaconObjectiveTask> CODEC`  
  _final_
- `int i`
- `int index`
- `HytaleLogger logger`
- `Vector3d offset`
- `Vector3d position`
- `KillSpawnBeaconObjectiveTaskAsset.ObjectiveSpawnBeacon spawnBeaconConfig`
- `KillSpawnBeaconObjectiveTaskAsset.ObjectiveSpawnBeacon[] spawnBeaconConfigs`
- `String spawnBeaconId`
- `LegacySpawnBeaconEntity> spawnBeaconPair`
- `UUIDComponent spawnBeaconUuidComponent`
- `Vector3d spawnPosition`
- `KillTaskTransaction transaction`
- `TransactionRecord[] transactionRecords`
- `return transactionRecords`
- `TransactionRecord[] transactionRecords`
- `return transactionRecords`
- `WorldLocationProvider worldLocationCondition`
- `BeaconSpawnWrapper wrapper`

#### Methods / Constructors

- **ctor** `add(offset)`
- **ctor** `build()`
- **ctor** `clone()`
- **ctor** `copyOf(transactionRecords, i + 1)`
- **ctor** `create(wrapper, spawnPosition, Vector3f.FORWARD, componentAccessor)`
- **ctor** `fail("Failed to find spawn beacon " + spawnBeaconId)`
- **ctor** `fail("Failed to find a valid position to spawn beacon " + spawnBeaconId)`
- **ctor** `for(int i = 0; i < spawnBeaconConfigs.length; i++)`
- **method** `KillSpawnBeaconObjectiveTaskAsset getAsset()`  
  _public_
- **ctor** `getAsset()`
- **ctor** `getBeaconSpawnWrapper(index)`
- **ctor** `getIndex(spawnBeaconId)`
- **ctor** `getLogger()`
- **ctor** `getOffset()`
- **ctor** `getPosition(componentAccessor)`
- **ctor** `getSpawnBeaconId()`
- **ctor** `getSpawnBeacons()`
- **ctor** `getWorldLocationProvider()`
- **ctor** `if(transactionRecords == null)`
- **ctor** `if(position == null)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `if(worldLocationCondition != null)`
- **ctor** `if(spawnPosition == null)`
- **method** `public KillSpawnBeaconObjectiveTask(@Nonnull KillSpawnBeaconObjectiveTaskAsset asset, int taskSetIndex, int taskIndex)`
- **method** `protected KillSpawnBeaconObjectiveTask()`
- **method** `TransactionRecord[] setup0(@Nonnull Objective objective, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `TransactionRecord[] setupSpawnBeacons(@Nonnull Objective objective, @Nonnull World world, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _private_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `toVector3d()`
- **ctor** `watch(transaction)`

