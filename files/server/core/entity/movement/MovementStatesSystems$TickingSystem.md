# server/core/entity/movement/MovementStatesSystems$TickingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/movement/MovementStatesSystems$TickingSystem.java`

## Types

### class `TickingSystem`

```java
public class TickingSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `MovementStatesComponent movementStatesComponent`
- `MovementStatesComponent> movementStatesComponentComponentType`
- `MovementStates newMovementStates`
- `Query<EntityStore> query`  
  _final_
- `MovementStates sentMovementStates`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `copyMovementStatesFrom(newMovementStates, sentMovementStates)`
- **method** `void copyMovementStatesFrom(@Nonnull MovementStates from, @Nonnull MovementStates to)`  
  _static_
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.movementStatesComponentComponentType)`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getMovementStates()`
- **ctor** `getMovementStates()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSentMovementStates()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo, @Nonnull MovementStatesComponent movementStatesComponent)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickingSystem(@Nonnull ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType, @Nonnull ComponentType<EntityStore, MovementStatesComponent> movementStatesComponentComponentType)`

