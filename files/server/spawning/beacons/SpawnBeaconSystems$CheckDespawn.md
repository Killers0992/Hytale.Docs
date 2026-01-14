# server/spawning/beacons/SpawnBeaconSystems$CheckDespawn.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/beacons/SpawnBeaconSystems$CheckDespawn.java`

## Types

### class `CheckDespawn`

```java
public class CheckDespawn extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `LegacySpawnBeaconEntity> componentType`
- `Instant despawnSelfAfter`
- `int i`
- `LegacySpawnBeaconEntity legacySpawnBeaconComponent`
- `HytaleLogger LOGGER`  
  _final_
- `NPCEntity npc`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `BeaconSpawnController spawnController`
- `BeaconSpawnWrapper spawnWrapper`
- `UUIDComponent uuidComponent`
- `World world`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **method** `public CheckDespawn(ComponentType<EntityStore, LegacySpawnBeaconEntity> componentType, ComponentType<EntityStore, InitialBeaconDelay> initialBeaconDelayComponentType)`
- **ctor** `clear()`
- **method** `void despawnAllSpawns(@Nonnull List<Ref<EntityStore>> spawnedEntities, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _private_
- **ctor** `for(int i = 0; i < spawnedEntities.size()`
- **ctor** `forEnclosingClass()`
- **ctor** `get(i)`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(ref, this.npcComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getDespawnSelfAfter()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSpawnController()`
- **ctor** `getSpawnWrapper()`
- **ctor** `getWorld()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `setToDespawn()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

