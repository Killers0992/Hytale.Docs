# server/core/modules/entity/player/PlayerMovementManagerSystems$PostAssignmentSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerMovementManagerSystems$PostAssignmentSystem.java`

## Types

### class `PostAssignmentSystem`

```java
public class PostAssignmentSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `MovementManager> MOVEMENT_MANAGER_COMPONENT_TYPE`
- `MovementManager movementManagerComponent`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **ctor** `getComponent(ref, MOVEMENT_MANAGER_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

