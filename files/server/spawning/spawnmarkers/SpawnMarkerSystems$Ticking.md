# server/spawning/spawnmarkers/SpawnMarkerSystems$Ticking.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/spawnmarkers/SpawnMarkerSystems$Ticking.java`

## Types

### class `Ticking`

```java
public class Ticking extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `int bound`
- `SpawnMarker cachedMarker`
- `SpawnMarkerEntity> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `double despawnAnimationTime`
- `SpawnMarkerEntity entity`
- `boolean hasPlayersInRange`
- `HeadRotation> headRotationComponentType`
- `int i`
- `int i`
- `boolean isDead`
- `ModelComponent modelComponent`
- `ModelComponent> modelComponentType`
- `NPCEntity npc`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `HeadRotation npcHeadRotation`
- `NPCEntity> npcPair`
- `Ref<EntityStore> npcRef`
- `Ref<EntityStore> npcRef`
- `Ref<EntityStore> npcRef`
- `InvalidatablePersistentRef[] npcReferences`
- `InvalidatablePersistentRef[] npcReferences`
- `TransformComponent npcTransform`
- `EntityStore>> playerSpatialComponent`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref1`
- `Ref<EntityStore> ref1`
- `InvalidatablePersistentRef reference`
- `PersistentRefCount> referenceIdComponentType`
- `PersistentRefCount refId`
- `PersistentRefCount refId`
- `ObjectList<Ref<EntityStore>> results`
- `Vector3f rotation`
- `EntityStore> spatialResource`
- `SpawnMarkerReference spawnMarkerReference`
- `StoredFlock storedFlock`
- `ObjectList<Ref<EntityStore>> tempStorageList`
- `NPCEntity>> tempStorageList`
- `ObjectList<Ref<EntityStore>> tempStorageList`
- `TransformComponent transform`
- `TransformComponent> transformComponentType`
- `World world`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **ctor** `add(npcRef)`
- **ctor** `assign(position)`
- **ctor** `assign(rotation)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `first()`
- **ctor** `for(InvalidatablePersistentRef reference : npcReferences)`
- **ctor** `for(int i = 0; i < tempStorageList.size()`
- **ctor** `for(InvalidatablePersistentRef reference : npcReferences)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `getCachedMarker()`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(ref, this.npcComponentType)`
- **ctor** `getComponent(ref, this.transformComponentType)`
- **ctor** `getComponent(ref, this.headRotationComponentType)`
- **ctor** `getComponent(npcRef, this.npcComponentType)`
- **ctor** `getComponent(npcRef, this.modelComponentType)`
- **ctor** `getComponent(index, this.referenceIdComponentType)`
- **ctor** `getComponent(index, this.referenceIdComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getDespawnAnimationTime()`
- **ctor** `getNpcReferences()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **ctor** `getResource(this.playerSpatialComponent)`
- **ctor** `getRotation()`
- **ctor** `getSpawnPosition()`
- **ctor** `getStoredFlock()`
- **ctor** `getTempStorageList()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getWorld()`
- **ctor** `if(storedFlock != null)`
- **ctor** `if(hasPlayersInRange)`
- **ctor** `if(npcRef != null)`
- **ctor** `if(refId != null)`
- **ctor** `if(npcRef == null)`
- **ctor** `if(refId != null)`
- **ctor** `increment()`
- **ctor** `increment()`
- **method** `new InvalidatablePersistentRef()`
- **ctor** `isEmpty()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `of(new ComponentType[] { componentType, this.transformComponentType })`
- **ctor** `run(_store -> { /* */ ObjectList<Ref<EntityStore>> tempStorageList = SpatialResource.getThreadLocalReferenceList()`
- **ctor** `run(_store -> { /* */ ObjectList<Ref<EntityStore>> tempStorageList = SpatialResource.getThreadLocalReferenceList()`
- **ctor** `second()`
- **ctor** `setDespawnStarted(false)`
- **ctor** `setDespawnStarted(true)`
- **ctor** `setNpcReferences(npcReferences)`
- **ctor** `setNpcReferences(null)`
- **ctor** `setRotation(rotation)`
- **ctor** `setTimeToDeactivation(despawnAnimationTime)`
- **ctor** `size()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public Ticking(ComponentType<EntityStore, SpawnMarkerEntity> componentType, ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> playerSpatialComponent)`
- **ctor** `while(i < bound)`

