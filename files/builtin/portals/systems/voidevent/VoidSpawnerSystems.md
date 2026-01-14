# builtin/portals/systems/voidevent/VoidSpawnerSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/systems/voidevent/VoidSpawnerSystems.java`

## Types

### class `VoidSpawnerSystems`

```java
final class VoidSpawnerSystems
```

#### Fields

- `int beaconAssetId`
- `Vector3d beaconPos`
- `BeaconSpawnWrapper beaconSpawnWrapper`
- `UUID beaconUuid`
- `PortalGameplayConfig gameplayConfig`
- `int i`
- `InvasionPortalConfig invasionPortalConfig`
- `String onSpawnParticles`
- `Vector3d position`
- `Query<EntityStore> QUERY`  
  _final_
- `String spawnBeacon`
- `Holder<EntityStore> spawnBeaconRef`
- `Ref<EntityStore> spawnBeaconRef`
- `List<String> spawnBeacons`
- `TransformComponent transform`
- `VoidEventConfig voidEventConfig`
- `VoidSpawner voidSpawner`
- `VoidSpawner voidSpawnerComponent`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `add(0.0D, 0.5D + 0.1D * i, 0.0D)`
- **ctor** `add(beaconUuid)`
- **ctor** `addEntity(spawnBeaconRef, AddReason.SPAWN)`
- **ctor** `for(int i = 0; i < spawnBeacons.size()`
- **ctor** `get(PortalGameplayConfig.class)`
- **ctor** `get(i)`
- **ctor** `getBeaconSpawnWrapper(beaconAssetId)`
- **ctor** `getIndexOrDefault(spawnBeacon, -1)`
- **ctor** `getInvasionPortalConfig()`
- **ctor** `getOnSpawnParticles()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRefFromUUID(spawnBeaconUuid)`
- **ctor** `getSpawnBeaconsList()`
- **ctor** `getUuid()`
- **ctor** `getVoidEvent()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(beaconAssetId == -1)`
- **ctor** `if(onSpawnParticles != null)`
- **ctor** `if(spawnBeaconRef != null)`
- **ctor** `log("Adding void spawner...")`
- **ctor** `log("No asset found for spawn beacon \"" + spawnBeacon + "\" in GameplayConfig for portal world")`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(spawnBeaconRef, RemoveReason.REMOVE)`

### class `Instantiate`

```java
static class Instantiate extends RefSystem<EntityStore>
```

#### Fields

- `int beaconAssetId`
- `Vector3d beaconPos`
- `BeaconSpawnWrapper beaconSpawnWrapper`
- `UUID beaconUuid`
- `PortalGameplayConfig gameplayConfig`
- `int i`
- `InvasionPortalConfig invasionPortalConfig`
- `String onSpawnParticles`
- `Vector3d position`
- `String spawnBeacon`
- `Holder<EntityStore> spawnBeaconRef`
- `Ref<EntityStore> spawnBeaconRef`
- `List<String> spawnBeacons`
- `TransformComponent transform`
- `VoidEventConfig voidEventConfig`
- `VoidSpawner voidSpawner`
- `VoidSpawner voidSpawnerComponent`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `add(0.0D, 0.5D + 0.1D * i, 0.0D)`
- **ctor** `add(beaconUuid)`
- **ctor** `addEntity(spawnBeaconRef, AddReason.SPAWN)`
- **ctor** `for(int i = 0; i < spawnBeacons.size()`
- **ctor** `get(PortalGameplayConfig.class)`
- **ctor** `get(i)`
- **ctor** `getBeaconSpawnWrapper(beaconAssetId)`
- **ctor** `getIndexOrDefault(spawnBeacon, -1)`
- **ctor** `getInvasionPortalConfig()`
- **ctor** `getOnSpawnParticles()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRefFromUUID(spawnBeaconUuid)`
- **ctor** `getSpawnBeaconsList()`
- **ctor** `getUuid()`
- **ctor** `getVoidEvent()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(beaconAssetId == -1)`
- **ctor** `if(onSpawnParticles != null)`
- **ctor** `if(spawnBeaconRef != null)`
- **ctor** `log("Adding void spawner...")`
- **ctor** `log("No asset found for spawn beacon \"" + spawnBeacon + "\" in GameplayConfig for portal world")`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(spawnBeaconRef, RemoveReason.REMOVE)`

