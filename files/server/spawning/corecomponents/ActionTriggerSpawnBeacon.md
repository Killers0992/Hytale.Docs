# server/spawning/corecomponents/ActionTriggerSpawnBeacon.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/corecomponents/ActionTriggerSpawnBeacon.java`

## Types

### class `ActionTriggerSpawnBeacon`

```java
public class ActionTriggerSpawnBeacon extends ActionBase
```

#### Fields

- `int beaconId`  
  _final_
- `FloodFillPositionSelector floodFillPositionSelectorComponent`
- `int range`  
  _final_
- `SpawnBeacon spawnBeaconComponent`
- `List<Ref<EntityStore>> spawnBeacons`
- `BeaconSpawnWrapper spawnWrapper`
- `Ref<EntityStore> targetRef`
- `int targetSlot`  
  _final_
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public ActionTriggerSpawnBeacon(@Nonnull BuilderActionTriggerSpawnBeacon builder, @Nonnull BuilderSupport support)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `for(Ref<EntityStore> spawnBeaconRef : spawnBeacons)`
- **ctor** `getBeaconId(support)`
- **ctor** `getMarkedEntityRef(this.targetSlot)`
- **ctor** `getRange(support)`
- **ctor** `getSpawnBeaconList()`
- **ctor** `getSpawnWrapper()`
- **ctor** `getTargetSlot(support)`
- **ctor** `if(this.targetSlot != Integer.MIN_VALUE)`
- **ctor** `manualTrigger(spawnBeaconRef, floodFillPositionSelectorComponent, targetRef, store)`
- **method** `void registerWithSupport(@Nonnull Role role)`  
  _public_
- **ctor** `requireSpawnBeaconDistance(this.range)`

