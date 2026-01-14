# builtin/adventure/objectives/markers/reachlocation/ReachLocationMarkerSystems$Ticking.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/markers/reachlocation/ReachLocationMarkerSystems$Ticking.java`

## Types

### class `Ticking`

```java
public class Ticking extends EntityTickingSystem<EntityStore> /* */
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

