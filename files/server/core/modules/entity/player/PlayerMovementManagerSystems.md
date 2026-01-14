# server/core/modules/entity/player/PlayerMovementManagerSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerMovementManagerSystems.java`

## Types

### class `PlayerMovementManagerSystems`

```java
public class PlayerMovementManagerSystems
```

#### Fields

- `MovementManager> MOVEMENT_MANAGER_COMPONENT_TYPE`
- `MovementManager> MOVEMENT_MANAGER_COMPONENT_TYPE`
- `MovementManager movementManagerComponent`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **ctor** `ensureComponent(MOVEMENT_MANAGER_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, MOVEMENT_MANAGER_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `AssignmentSystem`

```java
static class AssignmentSystem extends HolderSystem<EntityStore> /* */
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

### class `PostAssignmentSystem`

```java
static class PostAssignmentSystem extends RefSystem<EntityStore> /* */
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

