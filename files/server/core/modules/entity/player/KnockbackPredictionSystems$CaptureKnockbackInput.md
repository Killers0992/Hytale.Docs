# server/core/modules/entity/player/KnockbackPredictionSystems$CaptureKnockbackInput.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/KnockbackPredictionSystems$CaptureKnockbackInput.java`

## Types

### class `CaptureKnockbackInput`

```java
public class CaptureKnockbackInput extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `PlayerInput.AbsoluteMovement abs`
- `Vector3d client`
- `Vector3d clientLast`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `boolean hasWishMovement`
- `int i`
- `KnockbackSimulation knockbackSimulationComponent`
- `MovementStates movementStates`
- `PlayerInput playerInputComponent`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `List<PlayerInput.InputUpdate> queue`
- `PlayerInput.RelativeMovement rel`
- `Vector3d relativeMovement`
- `PlayerInput.InputUpdate update`
- `PlayerInput.WishMovement wish`

#### Methods / Constructors

- **ctor** `assign(client)`
- **ctor** `for(int i = 0; i < queue.size()`
- **ctor** `get(i)`
- **ctor** `getClientLastPosition()`
- **ctor** `getClientPosition()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getMovementUpdateQueue()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRelativeMovement()`
- **ctor** `if(update instanceof PlayerInput.AbsoluteMovement)`
- **method** `else if(update instanceof PlayerInput.RelativeMovement)`
- **method** `else if(update instanceof PlayerInput.WishMovement)`
- **ctor** `if(movementStates.jumping)`
- **ctor** `if(!hasWishMovement)`
- **ctor** `movementStates()`
- **ctor** `remove(i)`
- **ctor** `setClientFinished(true)`
- **ctor** `setClientMovementStates(movementStates)`
- **ctor** `setHadWishMovement(true)`
- **ctor** `setWasJumping(true)`
- **ctor** `subtract(clientLast)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

