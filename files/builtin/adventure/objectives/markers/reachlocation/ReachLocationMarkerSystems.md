# builtin/adventure/objectives/markers/reachlocation/ReachLocationMarkerSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/markers/reachlocation/ReachLocationMarkerSystems.java`

## Types

### class `ReachLocationMarkerSystems`

```java
public class ReachLocationMarkerSystems
```

#### Fields

- `ReachLocationMarkerAsset asset`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `return false`
- `int i`
- `HytaleLogger LOGGER`  
  _final_
- `String markerId`
- `Objective objective`
- `Objective objective`
- `ObjectiveDataStore objectiveDataStore`
- `ObjectiveDataStore objectiveDataStore`
- `Ref<EntityStore> otherEntityReference`
- `UUID otherUuid`
- `UUIDComponent otherUuidComponent`
- `Set<UUID> players`
- `EntityStore>> playerSpatialComponent`
- `Vector3d pos`
- `Vector3d position`
- `Set<UUID> previousPlayers`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `ReachLocationMarker> reachLocationMarkerComponent`
- `ReachLocationMarker reachLocationMarkerComponent`
- `ReachLocationMarker> reachLocationMarkerComponent`
- `ReachLocationMarker reachLocationMarkerComponent`
- `ObjectList<Ref<EntityStore>> results`
- `EntityStore> spatialResource`
- `Set<ObjectiveTaskRef<ReachLocationTask>> taskRefs`
- `Set<ObjectiveTaskRef<ReachLocationTask>> taskRefs`
- `ThreadLocal<Set<UUID>> THREAD_LOCAL_TEMP_UUIDS`  
  _final_
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `TransformComponent> transformComponentType`
- `UUIDComponent> uuidComponentType`

#### Methods / Constructors

- **ctor** `add(otherUuid)`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `public EntityAdded(ComponentType<EntityStore, ReachLocationMarker> reachLocationMarkerComponent)`
- **ctor** `for(ObjectiveTaskRef<ReachLocationTask> taskRef : taskRefs)`
- **ctor** `for(int i = 0; i < results.size()`
- **ctor** `for(ObjectiveTaskRef<ReachLocationTask> taskRef : taskRefs)`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `get(i)`
- **ctor** `getAsset(markerId)`
- **ctor** `getComponent(ref, this.reachLocationMarkerComponent)`
- **ctor** `getComponent(ref, this.transformComponentType)`
- **ctor** `getComponent(index, this.reachLocationMarkerComponent)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(otherEntityReference, this.uuidComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getMarkerId()`
- **ctor** `getObjectiveDataStore()`
- **ctor** `getObjectiveDataStore()`
- **ctor** `getPlayers()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.playerSpatialComponent)`
- **ctor** `getTaskRefsForType(ReachLocationTask.class)`
- **ctor** `getTaskRefsForType(ReachLocationTask.class)`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getUuid()`
- **ctor** `if(asset == null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `log("No ReachLocationMarkerAsset found for ID '%s', entity removed! %s", markerId, reachLocationMarkerComponent)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `onPlayerReachLocationMarker(store, otherEntityReference, markerId, objective)`
- **ctor** `setupMarker(objective, reachLocationMarkerComponent, pos, commandBuffer)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public Ticking(ComponentType<EntityStore, ReachLocationMarker> reachLocationMarkerComponent, ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> playerSpatialComponent)`
- **ctor** `withInitial(java.util.HashSet::new)`

### class `EntityAdded`

```java
static class EntityAdded extends RefSystem<EntityStore>
```

#### Fields

- `Objective objective`
- `ObjectiveDataStore objectiveDataStore`
- `Vector3d pos`
- `Query<EntityStore> query`  
  _final_
- `ReachLocationMarker> reachLocationMarkerComponent`
- `ReachLocationMarker reachLocationMarkerComponent`
- `Set<ObjectiveTaskRef<ReachLocationTask>> taskRefs`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`

#### Methods / Constructors

- **method** `public EntityAdded(ComponentType<EntityStore, ReachLocationMarker> reachLocationMarkerComponent)`
- **ctor** `for(ObjectiveTaskRef<ReachLocationTask> taskRef : taskRefs)`
- **ctor** `getComponent(ref, this.reachLocationMarkerComponent)`
- **ctor** `getComponent(ref, this.transformComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getObjectiveDataStore()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getTaskRefsForType(ReachLocationTask.class)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `setupMarker(objective, reachLocationMarkerComponent, pos, commandBuffer)`

### class `EnsureNetworkSendable`

```java
static class EnsureNetworkSendable extends HolderSystem<EntityStore> /* */
```

#### Fields

- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `Ticking`

```java
static class Ticking extends EntityTickingSystem<EntityStore>
```

#### Fields

- `ReachLocationMarkerAsset asset`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `return false`
- `int i`
- `String markerId`
- `Objective objective`
- `ObjectiveDataStore objectiveDataStore`
- `Ref<EntityStore> otherEntityReference`
- `UUID otherUuid`
- `UUIDComponent otherUuidComponent`
- `Set<UUID> players`
- `EntityStore>> playerSpatialComponent`
- `Vector3d position`
- `Set<UUID> previousPlayers`
- `Query<EntityStore> query`  
  _final_
- `ReachLocationMarker> reachLocationMarkerComponent`
- `ReachLocationMarker reachLocationMarkerComponent`
- `ObjectList<Ref<EntityStore>> results`
- `EntityStore> spatialResource`
- `Set<ObjectiveTaskRef<ReachLocationTask>> taskRefs`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `UUIDComponent> uuidComponentType`

#### Methods / Constructors

- **ctor** `add(otherUuid)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `for(int i = 0; i < results.size()`
- **ctor** `for(ObjectiveTaskRef<ReachLocationTask> taskRef : taskRefs)`
- **ctor** `get()`
- **ctor** `get(i)`
- **ctor** `getAsset(markerId)`
- **ctor** `getComponent(index, this.reachLocationMarkerComponent)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(otherEntityReference, this.uuidComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getMarkerId()`
- **ctor** `getObjectiveDataStore()`
- **ctor** `getPlayers()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.playerSpatialComponent)`
- **ctor** `getTaskRefsForType(ReachLocationTask.class)`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getUuid()`
- **ctor** `if(asset == null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `log("No ReachLocationMarkerAsset found for ID '%s', entity removed! %s", markerId, reachLocationMarkerComponent)`
- **ctor** `onPlayerReachLocationMarker(store, otherEntityReference, markerId, objective)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public Ticking(ComponentType<EntityStore, ReachLocationMarker> reachLocationMarkerComponent, ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> playerSpatialComponent)`

