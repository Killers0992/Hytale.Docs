# server/npc/movement/controllers/MotionControllerDive.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/controllers/MotionControllerDive.java`

## Types

### class `MotionControllerDive`

```java
public class MotionControllerDive extends MotionControllerBase /* */
```

#### Fields

- `double acceleration`  
  _final_
- `boolean canAct`
- `double climbSpeed`  
  _protected_
- `BlockCollisionData collision`
- `BlockCollisionData collision`
- `int COLLISION_MATERIALS_ACTIVE`  
  _final_
- `int COLLISION_MATERIALS_PASSIVE`  
  _final_
- `CollisionModule collisionModule`
- `double collisionStart`
- `double collisionStart`
- `boolean collisionWithSolid`  
  _protected_
- `double currentRelativeSpeed`  
  _protected_
- `double d`
- `return d`
- `double DAMPING_FACTOR`  
  _static_
- `double DEFAULT_SWIM_DEPTH`  
  _final_
- `double desiredDepthWeight`  
  _final_
- `Vector3d dir`
- `s distanceLeft`
- `s distanceLeft`
- `double distanceTravelled`
- `return distanceTravelled`
- `return dt`
- `return dt`
- `return dt`
- `return dt`
- `MotionControllerBase.AppliedVelocity entry`
- `float epsilonAngle`
- `return false`
- `return false`
- `double fastDiveThreshold`  
  _final_
- `double groundY`
- `float heading`
- `double hSpeed`
- `int i`
- `float inclinationAngle`
- `boolean isMoving`
- `double lowY`
- `double maxDistance`
- `double maxDiveDepth`  
  _final_
- `double maxFallSpeed`  
  _final_
- `float maxMoveTurnAngle`  
  _final_
- `float maxRotation`
- `double maxRotationSpeed`  
  _final_
- `double maxSinkSpeed`  
  _final_
- `double maxSpeed`
- `double maxVerticalSpeed`  
  _final_
- `double maxVerticalSpeed`
- `double maxWaterDepth`  
  _final_
- `double maxY`
- `double minDepthAboveGround`  
  _final_
- `double minDepthBelowSurface`  
  _final_
- `double minDiveDepth`  
  _final_
- `double minSpeedAfterForceSquared`  
  _final_
- `double minSpeedAfterForceSquared`
- `double minWaterDepth`  
  _final_
- `double minY`
- `s mov`
- `PositionProbeWater moveProbe`  
  _final_
- `boolean onGround`
- `float pitch`
- `Bisect pos`
- `Bisect pos`
- `valid pos`
- `Bisect pos`
- `valid pos`
- `Vector3d probeMovement`
- `PositionProbeWater probeMoveProbe`  
  _final_
- `Vector3d probePosition`
- `double relativeSwimDepth`  
  _final_
- `boolean saveSegments`
- `double sinkRatio`  
  _final_
- `double sinkSpeed`
- `with solid`
- `with solid`
- `double swimDepth`  
  _protected_
- `Vector3d tempDirection`  
  _final_
- `Vector3d tempPosition`  
  _final_
- `double time`
- `return time`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `return true`
- `float turnAngle`
- `String TYPE`  
  _final_
- `.4f v`
- `EnumSet<MotionKind> VALID_MOTIONS`  
  _final_
- `Velocity velocityComponent`
- `MotionController.VerticalRange verticalRange`  
  _final_
- `double vSpeed`
- `double waterLevel`
- `double y`

#### Methods / Constructors

- **ctor** `accelerateToTargetSpeed(this.climbSpeed, vSpeed, dt, this.acceleration, this.acceleration, -maxVerticalSpeed, maxVerticalSpeed)`
- **method** `void activate()`  
  _public_
- **ctor** `activate()`
- **ctor** `add(entry.velocity)`
- **ctor** `add(translation)`
- **ctor** `add(probeMovement)`
- **ctor** `addEndSegment(probePosition, false, 0.0D)`
- **ctor** `addEndSegment(probePosition, false, d)`
- **ctor** `addEndSegment(probePosition, false, distanceTravelled)`
- **ctor** `addHitGroundSegment(probePosition, distanceTravelled, collision.collisionNormal, collision.blockId)`
- **ctor** `addHitWallSegment(probePosition, false, distanceTravelled, collision.collisionNormal, collision.blockId)`
- **ctor** `addMoveSegment(probePosition, false, d)`
- **ctor** `addStartSegment(probePosition, false)`
- **ctor** `assign(1.0D, 1.0D, 1.0D)`
- **ctor** `assign(y, minY, maxY)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(dir.x, 0.0D, dir.z)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(this.forceVelocity)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(this.position)`
- **ctor** `assign(collision.collisionPoint)`
- **ctor** `assign(probePosition)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(collision.collisionPoint)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `bisect(ref, this.lastValidPosition, 0.0D, this.position, dt, this.position, componentAccessor)`
- **ctor** `bisect(ref, this.lastValidPosition, 0.0D, this.position, collisionStart, this.position, componentAccessor)`
- **method** `double bisect(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d validPosition, double validDistance, @Nonnull Vector3d invalidPosition, double invalidDistance, @Nonnull Vector3d result, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `double bisect(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d validPosition, @Nonnull Vector3d invalidPosition, @Nonnull Vector3d result, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `bisect(ref, this.tempPosition, 0.0D, probePosition, maxDistance, probePosition, componentAccessor)`
- **ctor** `bisect(ref, this.tempPosition, 0.0D, probePosition, distanceTravelled, probePosition, componentAccessor)`
- **ctor** `canAct(ref, componentAccessor)`
- **method** `boolean canAct(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean canRestAtPlace()`  
  _public_
- **ctor** `clamp(turnAngle, -maxRotation, maxRotation)`
- **ctor** `clamp(inclinationAngle, -maxRotation, maxRotation)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clearPitch()`
- **ctor** `clearYaw()`
- **method** `double computeMove(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull Steering steering, double dt, @Nonnull Vector3d translation, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `computeTranslation(translation, dt, heading, this.moveSpeed, this.climbSpeed)`
- **ctor** `computeTranslation(translation, dt, heading, this.moveSpeed, this.climbSpeed)`
- **method** `void computeTranslation(@Nonnull Vector3d translation, double dt, float heading, double moveSpeed, double climbSpeed)`  
  _private_
- **method** `void constrainRotations(Role role, @Nonnull TransformComponent transform)`  
  _public_
- **method** `void dampForceVelocity(@Nonnull Vector3d forceVelocity, double forceVelocityDamping, double interval, ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `disableSlides()`
- **ctor** `dumpCollisionResults()`
- **ctor** `dumpCollisionResults()`
- **method** `boolean estimateVelocity(Steering steering, @Nonnull Vector3d velocityOut)`  
  _public_
- **method** `double executeMove(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Vector3d translation, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `findCollisions(this.collisionBoundingBox, this.position, translation, this.collisionResult, componentAccessor)`
- **ctor** `findCollisions(this.collisionBoundingBox, probePosition, probeMovement, this.collisionResult, componentAccessor)`
- **ctor** `for(int i = 0; i < this.appliedVelocities.size()`
- **ctor** `get(i)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `getAcceleration()`
- **method** `double getCurrentMaxBodyRotationSpeed()`  
  _public_
- **method** `double getCurrentSpeed()`  
  _public_
- **method** `double getCurrentTurnRadius()`  
  _public_
- **method** `double getDampingDeceleration()`  
  _public_
- **method** `double getDesiredAltitudeWeight()`  
  _public_
- **ctor** `getDesiredDepthWeight()`
- **method** `MotionController.VerticalRange getDesiredVerticalRange(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getEpsilonAngle()`
- **ctor** `getFastDiveThreshold()`
- **ctor** `getFirstBlockCollision()`
- **ctor** `getFirstBlockCollision()`
- **method** `double getHeightOverGround()`  
  _public_
- **ctor** `getHeightOverGround()`
- **method** `float getMaxClimbAngle()`  
  _public_
- **ctor** `getMaxDiveDepth()`
- **ctor** `getMaxFallSpeed()`
- **ctor** `getMaximumSpeed()`
- **method** `double getMaximumSpeed()`  
  _public_
- **ctor** `getMaxMoveTurnAngle()`
- **ctor** `getMaxRotationSpeed()`
- **method** `float getMaxSinkAngle()`  
  _public_
- **ctor** `getMaxSinkSpeed()`
- **ctor** `getMaxVerticalSpeed()`
- **ctor** `getMaxWaterDepth()`
- **ctor** `getMinDepthAboveGround()`
- **ctor** `getMinDepthBelowSurface()`
- **ctor** `getMinDiveDepth()`
- **ctor** `getMinWaterDepth()`
- **ctor** `getPitch()`
- **ctor** `getPitch()`
- **ctor** `getSinkRatio()`
- **ctor** `getSpeed()`
- **ctor** `getSwimDepth()`
- **ctor** `getTranslation()`
- **method** `String getType()`  
  _public_
- **method** `double getWanderVerticalMovementRatio()`  
  _public_
- **ctor** `getY()`
- **ctor** `getYaw()`
- **ctor** `getYaw()`
- **ctor** `gravityDrag(sinkSpeed, 5.0D * this.gravity, dt, maxSpeed)`
- **ctor** `gravityDrag(this.forceVelocity.y, 5.0D * this.gravity, dt, maxSpeed)`
- **ctor** `gravityDrag(this.climbSpeed, 5.0D * this.gravity, dt, maxSpeed)`
- **ctor** `headingX(heading)`
- **ctor** `headingZ(heading)`
- **ctor** `if(minY > maxY)`
- **ctor** `if(this.collisionWithSolid)`
- **ctor** `if(this.debugModeSteer)`
- **ctor** `if(onGround)`
- **ctor** `if(collision == null)`
- **ctor** `if(this.debugModeMove)`
- **method** `else if(this.debugModeMove)`
- **ctor** `if(this.debugModeMove)`
- **method** `else if(this.debugModeMove)`
- **ctor** `if(this.debugModeMove)`
- **ctor** `if(collision == null)`
- **ctor** `if(this.debugModeMove)`
- **ctor** `if(this.debugModeMove)`
- **ctor** `if(saveSegments)`
- **ctor** `if(this.debugModeMove)`
- **ctor** `if(this.debugModeMove)`
- **method** `else if(this.debugModeMove)`
- **ctor** `if(saveSegments)`
- **ctor** `if(this.debugModeMove)`
- **ctor** `if(swimDepth < 0.0D)`
- **method** `new IllegalStateException("Invalid position")`
- **method** `new IllegalStateException("Invalid position")`
- **method** `new IllegalStateException("Invalid position")`
- **method** `new IllegalStateException("Invalid position")`
- **method** `new IllegalStateException("Invalid position")`
- **method** `new IllegalStateException("Invalid position")`
- **method** `boolean inAir()`  
  _public_
- **method** `boolean inWater()`  
  _public_
- **method** `boolean is2D()`  
  _public_
- **method** `boolean isFastMotionKind(double speed)`  
  _public_
- **ctor** `isInWater()`
- **method** `boolean isNearZero(float angle)`  
  _private_
- **ctor** `isOnGround()`
- **ctor** `isOnGround()`
- **ctor** `length()`
- **ctor** `log("Probe Move done: No collision - maxDistance=%s distanceLeft=%s", maxDistance, maxDistance - d)`
- **ctor** `log("Probe Move done: maxDistance=%s distanceLeft=%s", maxDistance, maxDistance - distanceTravelled)`
- **ctor** `max(groundY, lowY)`
- **ctor** `minValue(this.maxVerticalSpeed, this.maxSinkSpeed, this.maxFallSpeed)`
- **method** `public MotionControllerDive(@Nonnull BuilderSupport builderSupport, @Nonnull BuilderMotionControllerDive builder)`
- **ctor** `normalizeTurnAngle(heading)`
- **ctor** `normalizeTurnAngle(pitch)`
- **ctor** `of(MotionKind.SWIMMING, MotionKind.SWIMMING_TURNING, MotionKind.MOVING)`
- **ctor** `onGround()`
- **method** `boolean onGround()`  
  _public_
- **method** `new PositionProbeWater()`
- **method** `new PositionProbeWater()`
- **method** `double probeMove(@Nonnull Ref<EntityStore> ref, @Nonnull ProbeMoveData probeMoveData, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `probePosition(ref, this.collisionBoundingBox, this.position, this.collisionResult, this.swimDepth, componentAccessor)`
- **ctor** `processTriggers(ref, this.collisionResult, time / dt, componentAccessor)`
- **ctor** `processTriggers(ref, this.collisionResult, collisionStart, componentAccessor)`
- **method** `double relativeSwimDepthToBoundingBox(double swimDepth, @Nullable Box boundingBox, float eyeHeight)`  
  _static_
- **ctor** `relativeSwimDepthToHeight(ref, this.relativeSwimDepth, model, boundingBox, componentAccessor)`
- **method** `double relativeSwimDepthToHeight(double swimDepth, @Nullable Box boundingBox, float eyeHeight)`  
  _static_
- **method** `double relativeSwimDepthToHeight(@Nullable Ref<EntityStore> ref, double swimDepth, Model model, Box boundingBox, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `return(angle >= -epsilonAngle && angle <= epsilonAngle)`
- **ctor** `return(this.currentRelativeSpeed > this.fastDiveThreshold)`
- **ctor** `saveMotionKind()`
- **ctor** `scale(dt)`
- **ctor** `scale(dt)`
- **ctor** `setCollisionByMaterial(canAct ? 5 : 4)`
- **ctor** `setCollisionByMaterial(5)`
- **ctor** `setLogger(LOGGER)`
- **ctor** `setLogger(null)`
- **ctor** `setMotionKind(MotionKind.SWIMMING_TURNING)`
- **method** `void setMotionKind(MotionKind motionKind)`  
  _public_
- **ctor** `setMotionKind(motionKind)`
- **ctor** `setPitch(pitch)`
- **ctor** `setRoll(0.0F)`
- **ctor** `setYaw(heading)`
- **ctor** `setYaw(heading)`
- **method** `boolean shouldAlwaysUseGroundResistance()`  
  _protected_
- **method** `boolean shouldDampenAppliedVelocitiesY()`  
  _protected_
- **method** `void spawned()`  
  _public_
- **ctor** `startProbing()`
- **ctor** `turnAngle(heading, newHeading)`
- **ctor** `turnAngle(pitch, newPitch)`
- **method** `void updateModelParameters(Ref<EntityStore> ref, Model model, @Nonnull Box boundingBox, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `updateModelParameters(ref, model, boundingBox, componentAccessor)`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **ctor** `VerticalRange()`

