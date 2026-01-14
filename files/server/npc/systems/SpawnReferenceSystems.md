# server/npc/systems/SpawnReferenceSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/SpawnReferenceSystems.java`

## Types

### class `SpawnReferenceSystems`

```java
public class SpawnReferenceSystems
```

#### Fields

- `SpawnMarker cachedMarker`
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `Duration gameTimeRespawn`
- `Instant instant`
- `LegacySpawnBeaconEntity> legacySpawnBeaconComponent`
- `LegacySpawnBeaconEntity legacySpawnBeaconComponent`
- `LegacySpawnBeaconEntity legacySpawnBeaconComponent`
- `Ref<EntityStore> markerReference`
- `Ref<EntityStore> markerReference`
- `SpawnMarkerEntity markerTypeComponent`
- `SpawnMarkerEntity> markerTypeComponentType`
- `InvalidatablePersistentRef[] newReferences`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `NPCEntity> npcComponentType`
- `NPCEntity> npcEntityComponentType`
- `NPCEntity> npcEntityComponentType`
- `InvalidatablePersistentRef[] npcReferences`
- `int pos`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> spawnBeaconRef`
- `Ref<EntityStore> spawnBeaconRef`
- `BeaconSpawnController spawnController`
- `int spawnCount`
- `SpawnMarkerEntity spawnMarkerComponent`
- `SpawnMarkerEntity spawnMarkerComponent`
- `SpawnMarkerEntity> spawnMarkerEntityComponentType`
- `Ref<EntityStore> spawnMarkerRef`
- `Ref<EntityStore> spawnMarkerRef`
- `SpawnBeaconReference spawnReference`
- `SpawnMarkerReference spawnReferenceComponent`
- `SpawnMarkerReference spawnReferenceComponent`
- `SpawnBeaconReference spawnReferenceComponent`
- `SpawnMarkerReference spawnReferenceComponent`
- `SpawnBeaconReference spawnReferenceComponent`
- `SpawnMarkerReference> spawnReferenceComponentType`
- `SpawnBeaconReference> spawnReferenceComponentType`
- `SpawnMarkerReference> spawnReferenceComponentType`
- `SpawnBeaconReference> spawnReferenceComponentType`
- `StoredFlock storedFlock`
- `UUID uuid`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `UUIDComponent> uuidComponentComponentType`
- `int worldGenId`
- `WorldGenId worldGenIdComponent`
- `WorldGenId> worldGenIdComponentType`
- `WorldTimeResource> worldTimeResourceResourceType`

#### Methods / Constructors

- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.WARNING)`
- **ctor** `at(Level.WARNING)`
- **method** `public BeaconAddRemoveSystem(@Nonnull ComponentType<EntityStore, SpawnBeaconReference> spawnReferenceComponentType, @Nonnull ComponentType<EntityStore, LegacySpawnBeaconEntity> legacySpawnBeaconComponent)`
- **ctor** `clear()`
- **ctor** `decrementAndGetSpawnCount()`
- **ctor** `for(InvalidatablePersistentRef npcRef : npcReferences)`
- **ctor** `getCachedMarker()`
- **ctor** `getComponent(ref, this.spawnReferenceComponentType)`
- **ctor** `getComponent(markerReference, this.spawnMarkerEntityComponentType)`
- **ctor** `getComponent(ref, this.npcComponentType)`
- **ctor** `getComponent(markerReference, this.worldGenIdComponentType)`
- **ctor** `getComponent(markerReference, this.uuidComponentComponentType)`
- **ctor** `getComponent(ref, this.spawnReferenceComponentType)`
- **ctor** `getComponent(spawnMarkerRef, this.spawnMarkerEntityComponentType)`
- **ctor** `getComponent(ref, this.uuidComponentComponentType)`
- **ctor** `getComponent(ref, this.spawnReferenceComponentType)`
- **ctor** `getComponent(markerReference, this.legacySpawnBeaconComponent)`
- **ctor** `getComponent(ref, this.npcComponentType)`
- **ctor** `getComponent(ref, this.spawnReferenceComponentType)`
- **ctor** `getComponent(spawnBeaconRef, this.legacySpawnBeaconComponent)`
- **ctor** `getComponent(index, this.npcEntityComponentType)`
- **ctor** `getComponent(index, this.spawnReferenceComponentType)`
- **ctor** `getComponent(spawnMarkerRef, this.markerTypeComponentType)`
- **ctor** `getComponent(index, this.npcEntityComponentType)`
- **ctor** `getComponent(index, this.spawnReferenceComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getGameTime()`
- **ctor** `getNpcReferences()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResourceType()`
- **ctor** `getSpawnController()`
- **ctor** `getStoredFlock()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `if(gameTimeRespawn != null)`
- **ctor** `if(spawnMarkerRef != null)`
- **ctor** `if(spawnBeaconRef != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public MarkerAddRemoveSystem(@Nonnull ComponentType<EntityStore, SpawnMarkerReference> spawnReferenceComponentType, @Nonnull ComponentType<EntityStore, SpawnMarkerEntity> spawnMarkerEntityComponentType)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `of(new ComponentType[] { spawnReferenceComponentType, this.npcComponentType, this.uuidComponentComponentType })`
- **ctor** `of(new ComponentType[] { spawnReferenceComponentType, this.npcComponentType })`
- **ctor** `of(new ComponentType[] { spawnReferenceComponentType, this.npcEntityComponentType })`
- **ctor** `of(new ComponentType[] { spawnReferenceComponentType, this.npcEntityComponentType })`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `plus(gameTimeRespawn)`
- **ctor** `pollGameTimeRespawn()`
- **ctor** `refreshTimeout()`
- **ctor** `refreshTimeout()`
- **ctor** `refreshTimeoutCounter()`
- **ctor** `refreshTimeoutCounter()`
- **ctor** `refreshTimeoutCounter()`
- **ctor** `refreshTimeoutCounter()`
- **ctor** `refreshTimeoutCounter()`
- **ctor** `refreshTimeoutCounter()`
- **ctor** `setNpcReferences(newReferences)`
- **ctor** `setNpcReferences(null)`
- **ctor** `setSpawnAfter(instant)`
- **ctor** `setToDespawn()`
- **ctor** `setToDespawn()`
- **ctor** `setToDespawn()`
- **ctor** `switch(reason)`
- **ctor** `switch(reason)`
- **ctor** `switch(reason)`
- **ctor** `switch(reason)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickingSpawnBeaconSystem(@Nonnull ComponentType<EntityStore, SpawnBeaconReference> spawnReferenceComponentType)`
- **method** `public TickingSpawnMarkerSystem(@Nonnull ComponentType<EntityStore, SpawnMarkerReference> spawnReferenceComponentType, @Nonnull ComponentType<EntityStore, SpawnMarkerEntity> markerTypeComponentType)`

### class `MarkerAddRemoveSystem`

```java
static class MarkerAddRemoveSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `SpawnMarker cachedMarker`
- `HytaleLogger.Api context`
- `Duration gameTimeRespawn`
- `Instant instant`
- `Ref<EntityStore> markerReference`
- `SpawnMarkerEntity markerTypeComponent`
- `InvalidatablePersistentRef[] newReferences`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `InvalidatablePersistentRef[] npcReferences`
- `int pos`
- `Query<EntityStore> query`  
  _final_
- `int spawnCount`
- `SpawnMarkerEntity spawnMarkerComponent`
- `SpawnMarkerEntity> spawnMarkerEntityComponentType`
- `Ref<EntityStore> spawnMarkerRef`
- `SpawnMarkerReference spawnReferenceComponent`
- `SpawnMarkerReference spawnReferenceComponent`
- `SpawnMarkerReference> spawnReferenceComponentType`
- `StoredFlock storedFlock`
- `UUID uuid`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `UUIDComponent> uuidComponentComponentType`
- `int worldGenId`
- `WorldGenId worldGenIdComponent`
- `WorldGenId> worldGenIdComponentType`
- `WorldTimeResource> worldTimeResourceResourceType`

#### Methods / Constructors

- **ctor** `at(Level.FINE)`
- **ctor** `clear()`
- **ctor** `decrementAndGetSpawnCount()`
- **ctor** `for(InvalidatablePersistentRef npcRef : npcReferences)`
- **ctor** `getCachedMarker()`
- **ctor** `getComponent(ref, this.spawnReferenceComponentType)`
- **ctor** `getComponent(markerReference, this.spawnMarkerEntityComponentType)`
- **ctor** `getComponent(ref, this.npcComponentType)`
- **ctor** `getComponent(markerReference, this.worldGenIdComponentType)`
- **ctor** `getComponent(markerReference, this.uuidComponentComponentType)`
- **ctor** `getComponent(ref, this.spawnReferenceComponentType)`
- **ctor** `getComponent(spawnMarkerRef, this.spawnMarkerEntityComponentType)`
- **ctor** `getComponent(ref, this.uuidComponentComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getGameTime()`
- **ctor** `getNpcReferences()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResourceType()`
- **ctor** `getStoredFlock()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `if(gameTimeRespawn != null)`
- **method** `public MarkerAddRemoveSystem(@Nonnull ComponentType<EntityStore, SpawnMarkerReference> spawnReferenceComponentType, @Nonnull ComponentType<EntityStore, SpawnMarkerEntity> spawnMarkerEntityComponentType)`
- **ctor** `of(new ComponentType[] { spawnReferenceComponentType, this.npcComponentType, this.uuidComponentComponentType })`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `plus(gameTimeRespawn)`
- **ctor** `pollGameTimeRespawn()`
- **ctor** `refreshTimeout()`
- **ctor** `refreshTimeoutCounter()`
- **ctor** `setNpcReferences(newReferences)`
- **ctor** `setNpcReferences(null)`
- **ctor** `setSpawnAfter(instant)`
- **ctor** `switch(reason)`
- **ctor** `switch(reason)`

### class `BeaconAddRemoveSystem`

```java
static class BeaconAddRemoveSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `LegacySpawnBeaconEntity> legacySpawnBeaconComponent`
- `LegacySpawnBeaconEntity legacySpawnBeaconComponent`
- `LegacySpawnBeaconEntity legacySpawnBeaconComponent`
- `Ref<EntityStore> markerReference`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> spawnBeaconRef`
- `BeaconSpawnController spawnController`
- `SpawnBeaconReference spawnReference`
- `SpawnBeaconReference spawnReferenceComponent`
- `SpawnBeaconReference> spawnReferenceComponentType`

#### Methods / Constructors

- **method** `public BeaconAddRemoveSystem(@Nonnull ComponentType<EntityStore, SpawnBeaconReference> spawnReferenceComponentType, @Nonnull ComponentType<EntityStore, LegacySpawnBeaconEntity> legacySpawnBeaconComponent)`
- **ctor** `getComponent(ref, this.spawnReferenceComponentType)`
- **ctor** `getComponent(markerReference, this.legacySpawnBeaconComponent)`
- **ctor** `getComponent(ref, this.npcComponentType)`
- **ctor** `getComponent(ref, this.spawnReferenceComponentType)`
- **ctor** `getComponent(spawnBeaconRef, this.legacySpawnBeaconComponent)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSpawnController()`
- **ctor** `of(new ComponentType[] { spawnReferenceComponentType, this.npcComponentType })`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `refreshTimeoutCounter()`
- **ctor** `setToDespawn()`
- **ctor** `switch(reason)`
- **ctor** `switch(reason)`

### class `TickingSpawnMarkerSystem`

```java
static class TickingSpawnMarkerSystem extends EntityTickingSystem<EntityStore> /* */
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

### class `TickingSpawnBeaconSystem`

```java
static class TickingSpawnBeaconSystem extends EntityTickingSystem<EntityStore> /* */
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

