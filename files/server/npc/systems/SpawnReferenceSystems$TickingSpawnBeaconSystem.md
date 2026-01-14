# server/npc/systems/SpawnReferenceSystems$TickingSpawnBeaconSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/SpawnReferenceSystems$TickingSpawnBeaconSystem.java`

## Types

### class `TickingSpawnBeaconSystem`

```java
public class TickingSpawnBeaconSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `HytaleLogger.Api context`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `NPCEntity npcComponent`
- `NPCEntity> npcEntityComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> spawnBeaconRef`
- `SpawnBeaconReference spawnReferenceComponent`
- `SpawnBeaconReference> spawnReferenceComponentType`

#### Methods / Constructors

- **ctor** `at(Level.WARNING)`
- **ctor** `getComponent(index, this.npcEntityComponentType)`
- **ctor** `getComponent(index, this.spawnReferenceComponentType)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(spawnBeaconRef != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `of(new ComponentType[] { spawnReferenceComponentType, this.npcEntityComponentType })`
- **ctor** `refreshTimeoutCounter()`
- **ctor** `refreshTimeoutCounter()`
- **ctor** `setToDespawn()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickingSpawnBeaconSystem(@Nonnull ComponentType<EntityStore, SpawnBeaconReference> spawnReferenceComponentType)`

