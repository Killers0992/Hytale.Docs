# server/core/modules/entity/player/KnockbackPredictionSystems$SimulateKnockback.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/KnockbackPredictionSystems$SimulateKnockback.java`

## Types

### class `SimulateKnockback`

```java
public class SimulateKnockback extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `BoundingBox> BOUNDING_BOX_COMPONENT_TYPE`
- `BoundingBox boundingBoxComponent`
- `Vector3d checkPosition`
- `Vector3d checkPosition`
- `float clientDrag`
- `float clientFriction`
- `MovementStates clientStates`
- `MovementStates clientStates`
- `CollisionResult collisionResult`
- `Color color`
- `float converter`
- `Vector3d cycleMovementOffset`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `float drag`
- `float drag`
- `float friction`
- `float friction`
- `float friction`
- `return friction`
- `double gravityStep`
- `boolean hasCollidedX`
- `boolean hasCollidedY`
- `boolean hasCollidedZ`
- `Box hitBox`
- `float horizontalSpeed`
- `float horizontalSpeed`
- `int i`
- `int invertedGravityModifier`
- `KnockbackSimulation knockbackSimulationComponent`
- `Vector3d move`
- `int moveCycles`
- `< moveCycles`
- `MovementManager movementManagerComponent`
- `MovementSettings movementManagerSettings`
- `Vector3d movementOffset`
- `MovementStates movementStates`
- `MovementStatesComponent movementStatesComponent`
- `return newMinRange`
- `float newValue`
- `Vector3d particlePosition`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `EntityStore> playerSpatialResource`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `Ref<EntityStore> ref`
- `Vector3d rel`
- `Vector3d requestedVelocity`
- `ObjectList<Ref<EntityStore>> results`
- `Vector3d simPos`
- `Vector3d simPos`
- `Vector3d tempPosition`
- `double terminalVelocity`
- `float time`
- `TransformComponent transformComponent`
- `Vector3d velocity`
- `Vector3d velocity`
- `Vector3d velocity`
- `Vector3d velocity`
- `World world`

#### Methods / Constructors

- **ctor** `add(requestedVelocity.x * 0.18000000715255737D * movementManagerSettings.velocityResistance, requestedVelocity.y, requestedVelocity.z * 0.18000000715255737D * movementManagerSettings.velocityResistance)`
- **ctor** `add(0.0D, 9.999999747378752E-5D, 0.0D)`
- **ctor** `addScaled(rel, converter)`
- **ctor** `addScaled(rel, friction)`
- **ctor** `addScaled(velocity, 0.01666666753590107D)`
- **ctor** `applyMovementOffset(world, hitBox, knockbackSimulationComponent, movementStates, movementOffset)`
- **method** `void applyMovementOffset(@Nonnull World world, @Nonnull Box hitBox, @Nonnull KnockbackSimulation simulation, @Nonnull MovementStates movementStates, @Nonnull Vector3d movementOffset)`  
  _public_
- **ctor** `assign(requestedVelocity)`
- **ctor** `assign(0.0D)`
- **ctor** `assign(0.0D)`
- **ctor** `assign(0.0D)`
- **ctor** `assign(simPos)`
- **ctor** `assign(checkPosition)`
- **ctor** `assign(position)`
- **ctor** `checkCollision(simulation, world, hitBox, checkPosition, offset, KnockbackPredictionSystems.CollisionAxis.Y, collisionResult)`
- **ctor** `checkCollision(simulation, world, hitBox, checkPosition, offset, KnockbackPredictionSystems.CollisionAxis.Y, collisionResult)`
- **ctor** `checkCollision(simulation, world, hitBox, checkPosition, offset, KnockbackPredictionSystems.CollisionAxis.Y, collisionResult)`
- **method** `boolean checkCollision(@Nonnull KnockbackSimulation simulation, @Nonnull World world, @Nonnull Box hitBox, @Nonnull Vector3d position, Vector3d moveOffset, KnockbackPredictionSystems.CollisionAxis axis, @Nonnull CollisionResult result)`  
  _private_
- **ctor** `clone()`
- **ctor** `computeMoveForce(knockbackSimulationComponent, movementStates, movementManagerSettings)`
- **method** `float computeMoveForce(@Nonnull KnockbackSimulation simulation, @Nonnull MovementStates movementStates, @Nonnull MovementSettings movementSettings)`  
  _private_
- **method** `float convertToNewRange(float value, float oldMinRange, float oldMaxRange, float newMinRange, float newMaxRange)`  
  _static_
- **ctor** `convertWishMovement(knockbackSimulationComponent, movementStates, movementManagerSettings)`
- **method** `float convertWishMovement(@Nonnull KnockbackSimulation simulation, @Nonnull MovementStates movementStates, @Nonnull MovementSettings movementSettings)`  
  _private_
- **ctor** `doMoveCycle(world, hitBox, simulation, movementStates, cycleMovementOffset)`
- **method** `void doMoveCycle(@Nonnull World world, @Nonnull Box hitBox, @Nonnull KnockbackSimulation simulation, @Nonnull MovementStates movementStates, @Nonnull Vector3d offset)`  
  _private_
- **ctor** `for(int i = 0; i < moveCycles; i++)`
- **ctor** `getBoundingBox()`
- **ctor** `getCheckPosition()`
- **ctor** `getClientMovementStates()`
- **ctor** `getClientMovementStates()`
- **ctor** `getClientPosition()`
- **ctor** `getCollisionResult()`
- **ctor** `getComponent(index, BOUNDING_BOX_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getMovementOffset()`
- **ctor** `getMovementStates()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getRelativeMovement()`
- **ctor** `getRemainingTime()`
- **ctor** `getRequestedVelocity()`
- **ctor** `getSettings()`
- **ctor** `getSimPosition()`
- **ctor** `getSimPosition()`
- **ctor** `getSimVelocity()`
- **ctor** `getSimVelocity()`
- **ctor** `getSimVelocity()`
- **ctor** `getSimVelocity()`
- **ctor** `getTempPosition()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getWorld()`
- **ctor** `if(KnockbackPredictionSystems.DEBUG_KNOCKBACK_POSITION)`
- **ctor** `if(clientStates.flying)`
- **ctor** `if(clientStates.climbing && !clientStates.onGround)`
- **ctor** `if(clientStates.swimming)`
- **ctor** `if(velocity.y < terminalVelocity && gravityStep > 0.0D)`
- **method** `else if(velocity.y > terminalVelocity && gravityStep < 0.0D)`
- **ctor** `if(movementStates.onGround)`
- **ctor** `if(movementStates.falling)`
- **ctor** `if(time < 0.2F)`
- **ctor** `if(!movementStates.flying && !movementStates.climbing)`
- **ctor** `if(!clientStates.flying && !clientStates.climbing)`
- **ctor** `if(!movementStates.flying && !movementStates.climbing)`
- **ctor** `if(movementStates.onGround)`
- **ctor** `if(movementStates.onGround && offset.y < 0.0D)`
- **ctor** `if(!hasCollidedY)`
- **method** `else if(hasCollidedY)`
- **ctor** `if(offset.y <= 0.0D)`
- **ctor** `if(offset.x != 0.0D)`
- **ctor** `if(hasCollidedX)`
- **ctor** `if(offset.z != 0.0D)`
- **ctor** `if(hasCollidedZ)`
- **ctor** `max(velocity.y + gravityStep, terminalVelocity)`
- **ctor** `min(velocity.y + gravityStep, terminalVelocity)`
- **ctor** `reset()`
- **ctor** `reset()`
- **ctor** `reset()`
- **ctor** `setJumpCombo(0)`
- **ctor** `setRemainingTime(time)`
- **ctor** `setRemainingTime(0.0F)`
- **ctor** `setRemainingTime(0.0F)`
- **ctor** `setRemainingTime(0.0F)`
- **ctor** `setRequestedVelocityChangeType(null)`
- **ctor** `setWasOnGround(movementStates.onGround)`
- **ctor** `sqrt(velocity.x * velocity.x + velocity.z * velocity.z)`
- **ctor** `sqrt(velocity.x * velocity.x + velocity.z * velocity.z)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

