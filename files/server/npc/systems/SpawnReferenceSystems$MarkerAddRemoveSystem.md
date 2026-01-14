# server/npc/systems/SpawnReferenceSystems$MarkerAddRemoveSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/SpawnReferenceSystems$MarkerAddRemoveSystem.java`

## Types

### class `MarkerAddRemoveSystem`

```java
public class MarkerAddRemoveSystem extends RefSystem<EntityStore> /* */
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

