# server/npc/movement/controllers/MotionController.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/controllers/MotionController.java`

## Types

### interface `MotionController`

```java
public interface MotionController
```

#### Fields

- `double current`  
  _public_
- `double max`  
  _public_
- `double min`  
  _public_
- `MovementStatesComponent movementStatesComponent`
- `MovementStates states`
- `return true`
- `Velocity velocityComponent`

#### Methods / Constructors

- **method** `void activate()`
- **method** `void addForce(@Nonnull Vector3d paramVector3d, @Nullable VelocityConfig paramVelocityConfig)`
- **method** `new AssertionError()`
- **method** `new AssertionError()`
- **method** `void assign(double current, double min, double max)`  
  _public_
- **method** `void beforeInstructionMotion(double paramDouble)`
- **method** `void beforeInstructionSensorsAndActions(double paramDouble)`
- **method** `boolean canAct(@Nonnull Ref<EntityStore> paramRef, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `boolean canRestAtPlace()`
- **method** `void clearOverrides()`  
  _default_
- **method** `void constrainRotations(Role paramRole, TransformComponent paramTransformComponent)`
- **method** `void deactivate()`
- **ctor** `distanceSquaredTo(p2)`
- **method** `void enableHeadingBlending(double paramDouble1, Vector3d paramVector3d, double paramDouble2)`
- **method** `void enableHeadingBlending()`
- **method** `boolean estimateVelocity(Steering paramSteering, Vector3d paramVector3d)`
- **method** `void forceVelocity(@Nonnull Vector3d paramVector3d, @Nullable VelocityConfig paramVelocityConfig, boolean paramBoolean)`
- **method** `Vector3d getComponentSelector()`
- **method** `double getCurrentMaxBodyRotationSpeed()`
- **method** `double getCurrentSpeed()`
- **method** `double getCurrentTurnRadius()`
- **method** `double getDesiredAltitudeWeight()`
- **method** `VerticalRange getDesiredVerticalRange(@Nonnull Ref<EntityStore> paramRef, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `Vector3d getForce()`
- **method** `double getGravity()`
- **method** `double getHeightOverGround()`
- **method** `float getMaxClimbAngle()`
- **method** `double getMaximumSpeed()`
- **method** `float getMaxSinkAngle()`
- **ctor** `getMovementStates()`
- **method** `NavState getNavState()`
- **method** `Vector3d getPlanarComponentSelector()`
- **method** `Role getRole()`
- **method** `double getSquaredDistance(@Nonnull Vector3d p1, @Nonnull Vector3d p2, boolean useProjectedDistance)`  
  _default_
- **method** `double getTargetDeltaSquared()`
- **method** `double getThrottleDuration()`
- **method** `String getType()`
- **method** `double getWanderVerticalMovementRatio()`
- **method** `Vector3d getWorldAntiNormal()`
- **method** `Vector3d getWorldNormal()`
- **ctor** `if(null.$assertionsDisabled)`
- **method** `boolean inAir()`
- **method** `boolean inWater()`
- **method** `boolean is2D()`
- **method** `boolean isAvoidingBlockDamage()`
- **method** `boolean isForceRecomputePath()`
- **method** `boolean isInMovementState(@Nonnull Ref<EntityStore> ref, @Nonnull MovementState state, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `boolean isInProgress()`
- **ctor** `isInstance(this)`
- **method** `boolean isObstructed()`
- **method** `boolean isRelaxedMoveConstraints()`
- **method** `boolean isValidPosition(Vector3d paramVector3d, ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `boolean isWithinRange()`  
  _public_
- **method** `boolean matchesType(@Nonnull Class<? extends MotionController> clazz)`  
  _default_
- **method** `new MatchException(null, null)`
- **method** `boolean onGround()`
- **method** `double probeMove(@Nonnull Ref<EntityStore> paramRef, Vector3d paramVector3d1, Vector3d paramVector3d2, ProbeMoveData paramProbeMoveData, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `double probeMove(@Nonnull Ref<EntityStore> paramRef, ProbeMoveData paramProbeMoveData, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `void requireDepthProbing()`
- **method** `void requirePreciseMovement(Vector3d paramVector3d)`
- **ctor** `return(this.current >= this.min && this.current <= this.max)`
- **method** `void setAvoidingBlockDamage(boolean paramBoolean)`
- **method** `void setComponentSelector(Vector3d paramVector3d)`
- **method** `void setForceRecomputePath(boolean paramBoolean)`
- **method** `void setInertia(double paramDouble)`
- **method** `void setKnockbackScale(double paramDouble)`
- **method** `void setNavState(NavState paramNavState, double paramDouble1, double paramDouble2)`
- **method** `void setRelaxedMoveConstraints(boolean paramBoolean)`
- **method** `void setRole(Role paramRole)`
- **method** `void spawned()`
- **method** `boolean standingOnBlockOfType(int paramInt)`
- **method** `double steer(@Nonnull Ref<EntityStore> paramRef, @Nonnull Role paramRole, @Nonnull Steering paramSteering1, @Nonnull Steering paramSteering2, double paramDouble, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **ctor** `switch(state)`
- **method** `boolean translateToAccessiblePosition(Vector3d paramVector3d, Box paramBox, double paramDouble1, double paramDouble2, ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `void updateModelParameters(@Nullable Ref<EntityStore> paramRef, Model paramModel, Box paramBox, @Nullable ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `void updateMovementState(@Nonnull Ref<EntityStore> paramRef, @Nonnull MovementStates paramMovementStates, @Nonnull Steering paramSteering, @Nonnull Vector3d paramVector3d, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `void updatePhysicsValues(PhysicsValues paramPhysicsValues)`
- **method** `double waypointDistance(Vector3d paramVector3d1, Vector3d paramVector3d2)`
- **method** `double waypointDistance(@Nonnull Ref<EntityStore> paramRef, Vector3d paramVector3d, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `double waypointDistanceSquared(Vector3d paramVector3d1, Vector3d paramVector3d2)`
- **method** `double waypointDistanceSquared(@Nonnull Ref<EntityStore> paramRef, Vector3d paramVector3d, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `boolean willReceiveBlockDamage()`

### class `VerticalRange`

```java
static class VerticalRange
```

#### Fields

- `double current`  
  _public_
- `double max`  
  _public_
- `double min`  
  _public_

#### Methods / Constructors

- **method** `void assign(double current, double min, double max)`  
  _public_
- **method** `boolean isWithinRange()`  
  _public_
- **ctor** `return(this.current >= this.min && this.current <= this.max)`

