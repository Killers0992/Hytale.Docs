# server/core/modules/entity/player/PlayerMovementManagerSystems$AssignmentSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerMovementManagerSystems$AssignmentSystem.java`

## Types

### class `AssignmentSystem`

```java
public class AssignmentSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `MovementManager> MOVEMENT_MANAGER_COMPONENT_TYPE`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **ctor** `ensureComponent(MOVEMENT_MANAGER_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

