# server/spawning/beacons/SpawnBeaconSystems$EntityAdded.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/beacons/SpawnBeaconSystems$EntityAdded.java`

## Types

### class `EntityAdded`

```java
public class EntityAdded extends RefSystem<EntityStore> /* */
```

#### Fields

- `SpawnBeacon> componentType`
- `String config`
- `int index`
- `FloodFillPositionSelector positionSelector`
- `SpawnBeacon spawnBeaconComponent`
- `BeaconSpawnWrapper spawnWrapper`

#### Methods / Constructors

- **method** `public EntityAdded(ComponentType<EntityStore, SpawnBeacon> componentType)`
- **ctor** `getBeaconSpawnWrapper(index)`
- **ctor** `getComponent(ref, this.componentType)`
- **ctor** `getIndex(config)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSpawnConfigId()`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `log("Beacon %s removed due to missing spawn beacon type: %s", ref, config)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `setSpawnWrapper(spawnWrapper)`

