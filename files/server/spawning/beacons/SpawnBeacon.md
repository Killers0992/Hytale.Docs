# server/spawning/beacons/SpawnBeacon.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/beacons/SpawnBeacon.java`

## Types

### class `SpawnBeacon`

```java
public class SpawnBeacon extends Entity /* */
```

#### Fields

- `BuilderCodec<SpawnBeacon> CODEC`  
  _final_
- `int concurrentSpawns`
- `< concurrentSpawns`
- `return false`
- `FlockAsset flockDefinition`
- `int flockSize`
- `int i`
- `Vector3d position`
- `FloodFillPositionSelector positionSelectorComponent`
- `Role role`
- `int roleIndex`
- `RoleSpawnParameters roleSpawnParameters`
- `Vector3f rotation`
- `ISpawnableWithModel spawnable`
- `String spawnConfigId`  
  _private_
- `int spawnedCount`
- `SpawningContext spawningContext`  
  _final_
- `String spawnState`
- `BeaconSpawnWrapper spawnWrapper`  
  _private_
- `Player targetPlayerComponent`
- `Vector3d targetPos`
- `IntSet unspawnableRoles`  
  _final_
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `add(index)`
- **ctor** `build()`
- **ctor** `clear()`
- **ctor** `for(int i = 0; i < concurrentSpawns; i++)`
- **ctor** `forceRebuildCache()`
- **method** `SpawnBeacon> getComponentType()`
- **ctor** `getComponentType(SpawnBeacon.class)`
- **ctor** `getFlockDefinition()`
- **ctor** `getId()`
- **ctor** `getNpcSpawnState()`
- **ctor** `getPosition()`
- **ctor** `getRole()`
- **method** `String getSpawnConfigId()`  
  _public_
- **method** `BeaconSpawnWrapper getSpawnWrapper()`  
  _public_
- **ctor** `if(spawnState != null)`
- **method** `new IntOpenHashSet()`
- **method** `boolean isCollidable()`  
  _public_
- **method** `boolean isHiddenFromLivingEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean manualTrigger(@Nonnull Ref<EntityStore> ref, @Nonnull FloodFillPositionSelector positionSelector, @Nonnull Ref<EntityStore> targetRef, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void markUnspawnable(Ref<EntityStore> ref, int index, ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `void moveTo(@Nonnull Ref<EntityStore> ref, double locX, double locY, double locZ, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `moveTo(ref, locX, locY, locZ, componentAccessor)`
- **ctor** `newPosition()`
- **ctor** `newRotation()`
- **method** `void postSpawn(@Nonnull NPCEntity npc, @Nonnull Ref<EntityStore> selfRef, @Nonnull BeaconNPCSpawn spawn, Ref<EntityStore> targetRef, ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `releaseFull()`
- **ctor** `releaseFull()`
- **ctor** `remove()`
- **ctor** `return(spawnedCount != 0)`
- **ctor** `setCalculatePositionsAfter(SpawnBeaconSystems.POSITION_CALCULATION_DELAY_RANGE[1])`
- **ctor** `setSpawnable(spawnable)`
- **method** `void setSpawnWrapper(@Nonnull BeaconSpawnWrapper spawnWrapper)`  
  _public_
- **method** `public SpawnBeacon(World world)`
- **method** `public SpawnBeacon()`
- **method** `new SpawningContext()`
- **ctor** `super(world)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `tryGetCachedValidRole(roleIndex)`

