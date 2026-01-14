# server/core/modules/entity/player/KnockbackSimulation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/KnockbackSimulation.java`

## Types

### class `KnockbackSimulation`

```java
public class KnockbackSimulation implements Component<EntityStore>
```

#### Fields

- `float BLEND_DELAY`  
  _final_
- `Vector3d checkPosition`  
  _final_
- `boolean clientFinished`  
  _private_
- `Vector3d clientLastPosition`  
  _final_
- `MovementStates clientMovementStates`  
  _private_
- `Vector3d clientPosition`  
  _final_
- `CollisionResult collisionResult`  
  _final_
- `boolean hadWishMovement`  
  _private_
- `int jumpCombo`  
  _private_
- `float KNOCKBACK_SIMULATION_TIME`  
  _final_
- `Vector3d movementOffset`  
  _final_
- `Vector3d relativeMovement`  
  _final_
- `float remainingTime`  
  _private_
- `Vector3d requestedVelocity`  
  _final_
- `ChangeVelocityType requestedVelocityChangeType`  
  _private_
- `Vector3d simPosition`  
  _final_
- `KnockbackSimulation simulation`
- `return simulation`
- `Vector3d simVelocity`  
  _final_
- `Vector3d tempPosition`  
  _final_
- `float tickBuffer`  
  _private_
- `boolean tmp`
- `return tmp`
- `boolean wasJumping`  
  _private_
- `boolean wasOnGround`  
  _private_

#### Methods / Constructors

- **ctor** `add(velocity)`
- **method** `void addRequestedVelocity(@Nonnull Vector3d velocity)`  
  _public_
- **ctor** `assign(velocity)`
- **ctor** `assign(this.requestedVelocity)`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `new CollisionResult()`
- **method** `boolean consumeWasJumping()`  
  _public_
- **method** `Vector3d getCheckPosition()`  
  _public_
- **method** `Vector3d getClientLastPosition()`  
  _public_
- **method** `MovementStates getClientMovementStates()`  
  _public_
- **method** `Vector3d getClientPosition()`  
  _public_
- **method** `CollisionResult getCollisionResult()`  
  _public_
- **method** `KnockbackSimulation> getComponentType()`
- **method** `int getJumpCombo()`  
  _public_
- **ctor** `getKnockbackSimulationComponentType()`
- **method** `Vector3d getMovementOffset()`  
  _public_
- **method** `Vector3d getRelativeMovement()`  
  _public_
- **method** `float getRemainingTime()`  
  _public_
- **method** `Vector3d getRequestedVelocity()`  
  _public_
- **method** `ChangeVelocityType getRequestedVelocityChangeType()`  
  _public_
- **method** `Vector3d getSimPosition()`  
  _public_
- **method** `Vector3d getSimVelocity()`  
  _public_
- **method** `Vector3d getTempPosition()`  
  _public_
- **method** `float getTickBuffer()`  
  _public_
- **method** `boolean hadWishMovement()`  
  _public_
- **ctor** `if(this.requestedVelocityChangeType == null || this.requestedVelocityChangeType == ChangeVelocityType.Add)`
- **ctor** `if(this.requestedVelocityChangeType == null || this.requestedVelocityChangeType == ChangeVelocityType.Add)`
- **method** `boolean isClientFinished()`  
  _public_
- **method** `new KnockbackSimulation()`
- **method** `void reset()`  
  _public_
- **method** `void setClientFinished(boolean clientFinished)`  
  _public_
- **method** `void setClientMovementStates(MovementStates clientMovementStates)`  
  _public_
- **method** `void setHadWishMovement(boolean hadWishMovement)`  
  _public_
- **method** `void setJumpCombo(int jumpCombo)`  
  _public_
- **method** `void setRemainingTime(float remainingTime)`  
  _public_
- **method** `void setRequestedVelocity(@Nonnull Vector3d velocity)`  
  _public_
- **method** `void setRequestedVelocityChangeType(ChangeVelocityType requestedVelocityChangeType)`  
  _public_
- **method** `void setTickBuffer(float tickBuffer)`  
  _public_
- **method** `void setWasJumping(boolean wasJumping)`  
  _public_
- **method** `void setWasOnGround(boolean wasOnGround)`  
  _public_
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `boolean wasOnGround()`  
  _public_

