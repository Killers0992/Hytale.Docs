# builtin/adventure/objectives/markers/reachlocation/ReachLocationMarkerSystems$EntityAdded.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/markers/reachlocation/ReachLocationMarkerSystems$EntityAdded.java`

## Types

### class `EntityAdded`

```java
public class EntityAdded extends RefSystem<EntityStore> /* */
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

