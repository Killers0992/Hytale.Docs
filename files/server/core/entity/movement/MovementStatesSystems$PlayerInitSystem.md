# server/core/entity/movement/MovementStatesSystems$PlayerInitSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/movement/MovementStatesSystems$PlayerInitSystem.java`

## Types

### class `PlayerInitSystem`

```java
public class PlayerInitSystem extends RefSystem<EntityStore> /* */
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

