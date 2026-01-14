# server/core/entity/movement/MovementStatesSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/movement/MovementStatesSystems.java`

## Types

### class `MovementStatesSystems`

```java
public class MovementStatesSystems
```

#### Fields

- `SavedMovementStates movementStates`
- `MovementStatesComponent movementStatesComponent`
- `MovementStatesComponent movementStatesComponent`
- `MovementStatesComponent> movementStatesComponentComponentType`
- `MovementStatesComponent> movementStatesComponentComponentType`
- `MovementStatesComponent> movementStatesComponentType`
- `MovementStates newMovementStates`
- `PlayerWorldData perWorldData`
- `Player playerComponent`
- `Player> playerComponentType`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `MovementStates sentMovementStates`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`
- `World world`

#### Methods / Constructors

- **method** `public AddSystem(@Nonnull ComponentType<EntityStore, MovementStatesComponent> movementStatesComponentComponentType)`
- **method** `new ComponentUpdate()`
- **ctor** `copyMovementStatesFrom(newMovementStates, sentMovementStates)`
- **method** `void copyMovementStatesFrom(@Nonnull MovementStates from, @Nonnull MovementStates to)`  
  _static_
- **ctor** `ensureComponent(this.movementStatesComponentComponentType)`
- **ctor** `getComponent(ref, this.playerComponentType)`
- **ctor** `getComponent(ref, this.movementStatesComponentType)`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.movementStatesComponentComponentType)`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getLastMovementStates()`
- **ctor** `getMovementStates()`
- **ctor** `getMovementStates()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSentMovementStates()`
- **ctor** `getWorld()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public PlayerInitSystem(@Nonnull ComponentType<EntityStore, Player> playerComponentType, @Nonnull ComponentType<EntityStore, MovementStatesComponent> movementStatesComponentType)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo, @Nonnull MovementStatesComponent movementStatesComponent)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickingSystem(@Nonnull ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType, @Nonnull ComponentType<EntityStore, MovementStatesComponent> movementStatesComponentComponentType)`

### class `AddSystem`

```java
static class AddSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `MovementStatesComponent> movementStatesComponentComponentType`

#### Methods / Constructors

- **method** `public AddSystem(@Nonnull ComponentType<EntityStore, MovementStatesComponent> movementStatesComponentComponentType)`
- **ctor** `ensureComponent(this.movementStatesComponentComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `PlayerInitSystem`

```java
static class PlayerInitSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `SavedMovementStates movementStates`
- `MovementStatesComponent movementStatesComponent`
- `MovementStatesComponent> movementStatesComponentType`
- `PlayerWorldData perWorldData`
- `Player playerComponent`
- `Player> playerComponentType`
- `Query<EntityStore> query`  
  _final_
- `World world`

#### Methods / Constructors

- **ctor** `getComponent(ref, this.playerComponentType)`
- **ctor** `getComponent(ref, this.movementStatesComponentType)`
- **ctor** `getLastMovementStates()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getWorld()`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public PlayerInitSystem(@Nonnull ComponentType<EntityStore, Player> playerComponentType, @Nonnull ComponentType<EntityStore, MovementStatesComponent> movementStatesComponentType)`

### class `TickingSystem`

```java
static class TickingSystem extends EntityTickingSystem<EntityStore> /* */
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

