# server/core/entity/movement/MovementStatesSystems$AddSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/movement/MovementStatesSystems$AddSystem.java`

## Types

### class `AddSystem`

```java
public class AddSystem extends HolderSystem<EntityStore> /* */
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

