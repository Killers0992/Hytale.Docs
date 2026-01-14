# builtin/mounts/MountSystems$HandleMountInput.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/MountSystems$HandleMountInput.java`

## Types

### class `HandleMountInput`

```java
public class HandleMountInput extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `PlayerInput.AbsoluteMovement absolute`
- `PlayerInput.SetBody body`
- `MountController controller`
- `Set<Dependency<EntityStore>> deps`  
  _final_
- `PlayerInput.SetHead head`
- `int i`
- `PlayerInput input`
- `MountedComponent mounted`
- `MovementStatesComponent movementStatesComponent`
- `MovementStatesComponent movementStatesComponent`
- `PlayerInput.InputUpdate q`
- `Query<EntityStore> query`  
  _final_
- `List<PlayerInput.InputUpdate> queue`
- `Ref<EntityStore> ref`
- `PlayerInput.RelativeMovement relative`
- `PlayerInput.SetRiderMovementStates s`
- `PlayerInput.SetMovementStates s`
- `MovementStates states`
- `MovementStates states`
- `Ref<EntityStore> targetRef`
- `TransformComponent transform`
- `TransformComponent transform`
- `TransformComponent transform`

#### Methods / Constructors

- **ctor** `apply(commandBuffer, archetypeChunk, index)`
- **ctor** `apply(commandBuffer, archetypeChunk, index)`
- **ctor** `apply(commandBuffer, archetypeChunk, index)`
- **ctor** `apply(commandBuffer, archetypeChunk, index)`
- **ctor** `clear()`
- **ctor** `for(int i = 0; i < queue.size()`
- **ctor** `get(i)`
- **ctor** `getControllerType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getMountedToEntity()`
- **ctor** `getMovementUpdateQueue()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `if(q instanceof PlayerInput.SetRiderMovementStates)`
- **ctor** `if(q instanceof PlayerInput.RelativeMovement)`
- **method** `else if(q instanceof PlayerInput.AbsoluteMovement)`
- **method** `else if(q instanceof PlayerInput.SetMovementStates)`
- **method** `else if(q instanceof PlayerInput.SetBody)`
- **method** `else if(q instanceof PlayerInput.SetHead)`
- **ctor** `movementStates()`
- **ctor** `movementStates()`
- **ctor** `setMovementStates(states)`
- **ctor** `setMovementStates(states)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

