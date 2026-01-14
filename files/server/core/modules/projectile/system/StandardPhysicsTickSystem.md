# server/core/modules/projectile/system/StandardPhysicsTickSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/projectile/system/StandardPhysicsTickSystem.java`

## Types

### class `StandardPhysicsTickSystem`

```java
public class StandardPhysicsTickSystem extends EntityTickingSystem<EntityStore>
```

#### Fields

- `boolean allowRolling`
- `BlockCollisionProvider blockCollisionProvider`
- `int bounceCount`
- `Box boundingBox`
- `BoundingBox boundingBoxComponent`
- `EntityContactData contact`
- `Vector3d contactNormal`
- `Vector3d contactPosition`
- `Ref<EntityStore> contactRef`
- `Ref<EntityStore> creatorReference`
- `double density`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `boolean enteringWater`
- `EntityRefCollisionProvider entityCollisionProvider`
- `ForceProviderEntity forceProviderEntity`
- `ForceProvider[] forceProviders`
- `ForceProviderStandardState forceState`
- `double gravity`
- `boolean hitGround`
- `double mass`
- `double maxRelativeDistance`
- `Vector3d movement`
- `Vector3d moveOutOfSolidVelocity`
- `Vector3d nextMovement`
- `StandardPhysicsProvider physicsComponent`
- `StandardPhysicsConfig physicsConfig`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `RestingSupport restingSupport`
- `Ref<EntityStore> selfRef`
- `double speedAfter`
- `double speedBefore`
- `PhysicsBodyState stateAfter`
- `PhysicsBodyState stateBefore`
- `PhysicsBodyStateUpdater stateUpdater`
- `float timeDilationModifier`
- `TimeResource timeResource`
- `Vector3d tmpPosition`
- `TransformComponent transformComponent`
- `BlockTracker triggerTracker`
- `Vector3d velocity`
- `double velocityClip`
- `Velocity velocityComponent`
- `World world`

#### Methods / Constructors

- **ctor** `add(movement)`
- **ctor** `addScaled(moveOutOfSolidVelocity, dt)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(position)`
- **ctor** `assign(velocity)`
- **ctor** `assign(stateAfter.velocity)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(nextMovement)`
- **ctor** `assign(contactPosition)`
- **ctor** `assign(moveOutOfSolidVelocity)`
- **ctor** `assign(stateAfter.velocity)`
- **ctor** `assign(contactPosition)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assignVelocityTo(velocity)`
- **ctor** `clear()`
- **ctor** `clone()`
- **ctor** `computeNearest(commandBuffer, boundingBox, position, movement, selfRef, creatorReference)`
- **ctor** `computeReflectedVector(velocity, contactNormal, velocity)`
- **ctor** `convertToForces(dt, mass)`
- **ctor** `decrementVelocityExtremaCount()`
- **ctor** `equals(Vector3d.UP)`
- **ctor** `finishTick(transformComponent, velocityComponent)`
- **ctor** `finishTick(transformComponent, velocityComponent)`
- **ctor** `finishTick(transformComponent, velocityComponent)`
- **ctor** `finishTick(transformComponent, velocityComponent)`
- **ctor** `getBlockCollisionProvider()`
- **ctor** `getBounceCount()`
- **ctor** `getBoundingBox()`
- **ctor** `getContact(0)`
- **ctor** `getContactNormal()`
- **ctor** `getContactPosition()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getDisplacedMass()`
- **ctor** `getDisplacedMass()`
- **ctor** `getDragCoefficient(density)`
- **ctor** `getDragCoefficient(density)`
- **ctor** `getEnterFluid()`
- **ctor** `getEntityCollisionProvider()`
- **ctor** `getEntityReference()`
- **ctor** `getForceProviderEntity()`
- **ctor** `getForceProviders()`
- **ctor** `getForceProviderStandardState()`
- **ctor** `getGravity()`
- **ctor** `getLeaveFluid()`
- **ctor** `getMovement()`
- **ctor** `getMoveOutOfSolidVelocity()`
- **ctor** `getNextMovement()`
- **ctor** `getPhysicsConfig()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getRestingSupport()`
- **ctor** `getStateAfter()`
- **ctor** `getStateBefore()`
- **ctor** `getStateUpdater()`
- **ctor** `getTimeDilationModifier()`
- **ctor** `getTps()`
- **ctor** `getTriggerTracker()`
- **ctor** `getVelocity()`
- **ctor** `getWorld()`
- **ctor** `if(velocityClip > 0.0D && velocityClip < 1.0D)`
- **ctor** `if(enteringWater)`
- **ctor** `if(allowRolling)`
- **ctor** `incrementBounces()`
- **ctor** `isAllowRolling()`
- **ctor** `onBounce(selfRef, position, commandBuffer)`
- **ctor** `onImpact(selfRef, position, null, null, commandBuffer)`
- **ctor** `reset()`
- **ctor** `rest(world, boundingBox, position)`
- **ctor** `scale(dt)`
- **ctor** `setBounced(false)`
- **ctor** `setCollisionStart(maxRelativeDistance)`
- **ctor** `setDisplacedMass(0.0D)`
- **ctor** `setEnterFluid(Double.MAX_VALUE)`
- **ctor** `setForceProviderStandardState(forceState)`
- **ctor** `setInFluid(true)`
- **ctor** `setInFluid(false)`
- **ctor** `setLeaveFluid(-1.7976931348623157E308D)`
- **ctor** `setMovedInsideSolid(false)`
- **ctor** `setOnGround(false)`
- **ctor** `setOnGround(hitGround)`
- **ctor** `setOnGround(hitGround)`
- **ctor** `setSliding(true)`
- **ctor** `setSliding(false)`
- **ctor** `setState(StandardPhysicsProvider.STATE.ACTIVE)`
- **ctor** `setState(StandardPhysicsProvider.STATE.ACTIVE)`
- **ctor** `setState(StandardPhysicsProvider.STATE.ACTIVE)`
- **ctor** `setState(StandardPhysicsProvider.STATE.ACTIVE)`
- **ctor** `setState(StandardPhysicsProvider.STATE.INACTIVE)`
- **ctor** `setState(StandardPhysicsProvider.STATE.RESTING)`
- **ctor** `setSubSurfaceVolume(0.0D)`
- **ctor** `setVelocityExtremaCount(2)`
- **ctor** `setVelocityExtremaCount(2)`
- **ctor** `setWorld(world)`
- **ctor** `setZero()`
- **ctor** `subtract(position)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `updateVelocity(velocity)`

