# server/spawning/spawnmarkers/SpawnMarkerSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/spawnmarkers/SpawnMarkerSystems.java`

## Types

### class `SpawnMarkerSystems`

```java
public class SpawnMarkerSystems
```

#### Fields

- `int bound`
- `SpawnMarker cachedMarker`
- `SpawnMarkerEntity> componentType`
- `SpawnMarkerEntity> componentType`
- `SpawnMarkerEntity> componentType`
- `SpawnMarkerEntity> componentType`
- `SpawnMarkerEntity> componentType`
- `HytaleLogger.Api context`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `double despawnAnimationTime`
- `SpawnMarkerEntity entity`
- `SpawnMarkerEntity entity`
- `SpawnMarkerEntity entity`
- `SpawnMarkerEntity entity`
- `FromWorldGen> fromWorldGenComponentType`
- `boolean hasPlayersInRange`
- `HeadRotation> headRotationComponentType`
- `int i`
- `int i`
- `boolean isDead`
- `HytaleLogger LOGGER`  
  _final_
- `SpawnMarkerEntity marker`
- `SpawnMarker marker`
- `ModelComponent modelComponent`
- `ModelComponent> modelComponentType`
- `Model.ModelReference modelReference`
- `Nameplate> nameplateComponentType`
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
- `PersistentModel> persistentModelComponentType`
- `EntityStore>> playerSpatialComponent`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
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
- `BsonDocument spawnMarker`
- `SpawnMarkerReference spawnMarkerReference`
- `StoredFlock storedFlock`
- `ObjectList<Ref<EntityStore>> tempStorageList`
- `NPCEntity>> tempStorageList`
- `ObjectList<Ref<EntityStore>> tempStorageList`
- `TransformComponent transform`
- `TransformComponent> transformComponentType`
- `BsonDocument> unknownComponents`
- `UnknownComponents<EntityStore>> unknownComponentsComponentType`
- `UUIDComponent> uuidComponentType`
- `UUIDComponent> uuidComponentType`
- `World world`
- `int worldgenId`
- `WorldGenId> worldGenIdComponentType`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **ctor** `add(npcRef)`
- **ctor** `assign(position)`
- **ctor** `assign(rotation)`
- **ctor** `at(Level.FINE)`
- **method** `public CacheMarker(ComponentType<EntityStore, SpawnMarkerEntity> componentType)`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `public EntityAdded(ComponentType<EntityStore, SpawnMarkerEntity> componentType)`
- **method** `public EntityAddedFromExternal(ComponentType<EntityStore, SpawnMarkerEntity> componentType)`
- **ctor** `first()`
- **ctor** `firstSet()`
- **ctor** `for(InvalidatablePersistentRef reference : npcReferences)`
- **ctor** `for(int i = 0; i < tempStorageList.size()`
- **ctor** `for(InvalidatablePersistentRef reference : npcReferences)`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `getCachedMarker()`
- **ctor** `getComponent(ref, this.componentType)`
- **ctor** `getComponent(ref, this.componentType)`
- **ctor** `getComponent(ref, this.componentType)`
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
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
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
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getDespawnAnimationTime()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getNpcReferences()`
- **ctor** `getPreClearMarkersGroup()`
- **ctor** `getPreClearMarkersGroup()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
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
- **ctor** `getUnknownComponents()`
- **ctor** `getUnknownComponentType()`
- **ctor** `getWorld()`
- **ctor** `if(marker == null)`
- **ctor** `if(storedFlock != null)`
- **ctor** `if(hasPlayersInRange)`
- **ctor** `if(npcRef != null)`
- **ctor** `if(refId != null)`
- **ctor** `if(npcRef == null)`
- **ctor** `if(refId != null)`
- **ctor** `increment()`
- **ctor** `increment()`
- **ctor** `intValue()`
- **method** `new InvalidatablePersistentRef()`
- **ctor** `isEmpty()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `of(new ComponentType[] { componentType, this.transformComponentType })`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `refreshTimeout()`
- **ctor** `remove("SpawnMarker")`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `run(_store -> { /* */ ObjectList<Ref<EntityStore>> tempStorageList = SpatialResource.getThreadLocalReferenceList()`
- **ctor** `run(_store -> { /* */ ObjectList<Ref<EntityStore>> tempStorageList = SpatialResource.getThreadLocalReferenceList()`
- **ctor** `second()`
- **ctor** `setCachedMarker(marker)`
- **ctor** `setDespawnStarted(false)`
- **ctor** `setDespawnStarted(true)`
- **ctor** `setGameTimeRespawn(null)`
- **ctor** `setNpcReferences(npcReferences)`
- **ctor** `setNpcReferences(null)`
- **ctor** `setRespawnCounter(0.0D)`
- **ctor** `setRotation(rotation)`
- **ctor** `setSpawnAfter(null)`
- **ctor** `setSpawnCount(0)`
- **ctor** `setTimeToDeactivation(despawnAnimationTime)`
- **ctor** `size()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public Ticking(ComponentType<EntityStore, SpawnMarkerEntity> componentType, ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> playerSpatialComponent)`
- **ctor** `while(i < bound)`

### class `LegacyEntityMigration`

```java
static class LegacyEntityMigration extends EntityModule.MigrationSystem /* */
```

#### Fields

- `SpawnMarkerEntity marker`
- `Model.ModelReference modelReference`
- `Nameplate> nameplateComponentType`
- `PersistentModel> persistentModelComponentType`
- `Query<EntityStore> query`  
  _final_
- `BsonDocument spawnMarker`
- `BsonDocument> unknownComponents`
- `UnknownComponents<EntityStore>> unknownComponentsComponentType`
- `UUIDComponent> uuidComponentType`
- `int worldgenId`

#### Methods / Constructors

- **ctor** `firstSet()`
- **ctor** `get()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getUnknownComponents()`
- **ctor** `getUnknownComponentType()`
- **ctor** `intValue()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `remove("SpawnMarker")`

### class `EnsureNetworkSendable`

```java
static class EnsureNetworkSendable extends HolderSystem<EntityStore>
```

#### Fields

- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `CacheMarker`

```java
static class CacheMarker extends RefSystem<EntityStore>
```

#### Fields

- `SpawnMarkerEntity> componentType`
- `SpawnMarkerEntity entity`
- `SpawnMarker marker`

#### Methods / Constructors

- **method** `public CacheMarker(ComponentType<EntityStore, SpawnMarkerEntity> componentType)`
- **ctor** `getComponent(ref, this.componentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(marker == null)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `setCachedMarker(marker)`

### class `EntityAdded`

```java
static class EntityAdded extends RefSystem<EntityStore> /* */
```

#### Fields

- `SpawnMarkerEntity> componentType`
- `HytaleLogger.Api context`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `SpawnMarkerEntity entity`
- `Query<EntityStore> query`  
  _final_
- `UUIDComponent> uuidComponentType`

#### Methods / Constructors

- **ctor** `at(Level.FINE)`
- **method** `public EntityAdded(ComponentType<EntityStore, SpawnMarkerEntity> componentType)`
- **ctor** `getComponent(ref, this.componentType)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `refreshTimeout()`

### class `EntityAddedFromExternal`

```java
static class EntityAddedFromExternal extends RefSystem<EntityStore> /* */
```

#### Fields

- `SpawnMarkerEntity> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `SpawnMarkerEntity entity`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `public EntityAddedFromExternal(ComponentType<EntityStore, SpawnMarkerEntity> componentType)`
- **ctor** `getComponent(ref, this.componentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPreClearMarkersGroup()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `setGameTimeRespawn(null)`
- **ctor** `setRespawnCounter(0.0D)`
- **ctor** `setSpawnAfter(null)`
- **ctor** `setSpawnCount(0)`

### class `AddedFromWorldGen`

```java
static class AddedFromWorldGen extends HolderSystem<EntityStore>
```

#### Fields

- `SpawnMarkerEntity> componentType`
- `FromWorldGen> fromWorldGenComponentType`
- `Query<EntityStore> query`  
  _final_
- `WorldGenId> worldGenIdComponentType`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPreClearMarkersGroup()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `Ticking`

```java
static class Ticking extends EntityTickingSystem<EntityStore> /* */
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

