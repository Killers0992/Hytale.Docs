# server/npc/systems/SpawnReferenceSystems$TickingSpawnMarkerSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/SpawnReferenceSystems$TickingSpawnMarkerSystem.java`

## Types

### class `TickingSpawnMarkerSystem`

```java
public class TickingSpawnMarkerSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `HytaleLogger.Api context`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `SpawnMarkerEntity> markerTypeComponentType`
- `NPCEntity npcComponent`
- `NPCEntity> npcEntityComponentType`
- `Query<EntityStore> query`  
  _final_
- `SpawnMarkerEntity spawnMarkerComponent`
- `Ref<EntityStore> spawnMarkerRef`
- `SpawnMarkerReference spawnReferenceComponent`
- `SpawnMarkerReference> spawnReferenceComponentType`

#### Methods / Constructors

- **ctor** `at(Level.WARNING)`
- **ctor** `getComponent(index, this.npcEntityComponentType)`
- **ctor** `getComponent(index, this.spawnReferenceComponentType)`
- **ctor** `getComponent(spawnMarkerRef, this.markerTypeComponentType)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(spawnMarkerRef != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `of(new ComponentType[] { spawnReferenceComponentType, this.npcEntityComponentType })`
- **ctor** `refreshTimeout()`
- **ctor** `refreshTimeoutCounter()`
- **ctor** `refreshTimeoutCounter()`
- **ctor** `setToDespawn()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickingSpawnMarkerSystem(@Nonnull ComponentType<EntityStore, SpawnMarkerReference> spawnReferenceComponentType, @Nonnull ComponentType<EntityStore, SpawnMarkerEntity> markerTypeComponentType)`

