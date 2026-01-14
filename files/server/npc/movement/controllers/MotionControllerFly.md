# server/npc/movement/controllers/MotionControllerFly.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/controllers/MotionControllerFly.java`

## Types

### class `MotionControllerFly`

```java
public class MotionControllerFly extends MotionControllerBase
```

#### Fields

- `double above`
- `double acceleration`  
  _final_
- `double adjust`
- `boolean autoLevel`  
  _final_
- `double below`
- `BlockChunk blockChunkComponent`
- `double c`
- `boolean canAct`
- `ChunkColumn chunkColumnComponent`
- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreAccessor`
- `BlockCollisionData collision`
- `int COLLISION_MATERIALS_ACTIVE`  
  _final_
- `int COLLISION_MATERIALS_PASSIVE`  
  _final_
- `float constrainedRoll`
- `double cosinePitch`
- `double currentRelativeSpeed`  
  _protected_
- `float dampedRoll`
- `double DAMPING_FACTOR`  
  _final_
- `String debugPrefix`
- `double deceleration`  
  _final_
- `float deltaRoll`
- `double[] desiredAltitudeOverride`  
  _protected_
- `double desiredAltitudeWeight`  
  _final_
- `float desiredRoll`
- `double diffSpeed`
- `double dirX`
- `double dirZ`
- `double distance`
- `double distanceFactor`
- `return distanceFactor`
- `double dotXZ`
- `return dt`
- `return dt`
- `return dt`
- `return dt`
- `MotionControllerBase.AppliedVelocity entry`
- `float expPitch`
- `float expYaw`
- `return false`
- `return false`
- `return false`
- `return false`
- `double fastFlyThreshold`  
  _final_
- `int i`
- `int ix`
- `int iy`
- `int iz`
- `float lastRoll`  
  _protected_
- `double lastSpeed`  
  _protected_
- `Vector3d lastVelocity`  
  _final_
- `int lastVerticalPositionX`  
  _protected_
- `int lastVerticalPositionZ`  
  _protected_
- `float maxClimbAngle`  
  _final_
- `double maxClimbSpeed`  
  _final_
- `double maxFallSpeed`  
  _final_
- `double maxFallSpeed`
- `double maxHeightOverGround`  
  _final_
- `float maxRollAngle`  
  _final_
- `float maxRollSpeed`  
  _final_
- `float maxRollTurnAngle`
- `float maxRollTurnCosine`
- `float maxRotationAngle`
- `float maxSinkAngle`  
  _final_
- `double maxSinkSpeed`  
  _final_
- `double maxSinkSpeedFluid`  
  _final_
- `double maxSpeed`
- `float maxTurnSpeed`  
  _final_
- `double maxY`
- `double minAirSpeed`  
  _final_
- `double minHeightOverGround`  
  _final_
- `double minSpeed`
- `double minSpeedAfterForceSquared`  
  _protected_
- `double minY`
- `double mL`
- `PositionProbeAir moveProbe`  
  _final_
- `double mX`
- `double mZ`
- `float newPitch`
- `float newYaw`
- `boolean onGround`
- `float pitch`
- `Execute pos`
- `collision pos`
- `Collision pos`
- `step pos`
- `Vector3d position`
- `PositionProbeAir probeMoveProbe`  
  _final_
- `boolean probeOnly`
- `float rollDamping`  
  _final_
- `float rollTurnCosine`
- `float rollTurnStrength`
- `double s`
- `boolean saveSegments`
- `double scale`
- `double scale`
- `double sinePitch`
- `double sinkRatio`  
  _final_
- `double sinMaxClimbAngle`  
  _final_
- `double sinMaxSinkAngle`  
  _final_
- `double speedFactor`
- `double speedLimit`
- `double steeringSpeed`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `float turnPitch`
- `float turnYaw`
- `String TYPE`  
  _final_
- `MotionController.VerticalRange verticalRange`  
  _final_
- `World world`
- `double y`
- `float yaw`

#### Methods / Constructors

- **ctor** `accelerateDrag(translation.y, -this.gravity, dt, maxFallSpeed)`
- **ctor** `add(entry.velocity)`
- **ctor** `add(translation)`
- **ctor** `addEndSegment(position, true, distance)`
- **ctor** `addHitGroundSegment(position, distance, collision.collisionNormal, collision.blockId)`
- **ctor** `addHitWallSegment(position, false, distance, collision.collisionNormal, collision.blockId)`
- **ctor** `addMoveSegment(position, false, distance)`
- **ctor** `addStartSegment(position, false)`
- **ctor** `assign(1.0D, 1.0D, 1.0D)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(this.forceVelocity)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(translation)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(translation)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(translation)`
- **ctor** `assign(y, y, y)`
- **ctor** `assign(y, y, y)`
- **ctor** `assign(y, minY, maxY)`
- **ctor** `assign(position)`
- **ctor** `assign(collision.collisionPoint)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(Vector3d.ZERO)`
- **method** `boolean canAct(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean canRestAtPlace()`  
  _public_
- **ctor** `clamp(expPitch, -this.maxSinkAngle, this.maxClimbAngle)`
- **ctor** `clamp(steeringSpeed, minSpeed, maxSpeed)`
- **ctor** `clamp(dampedRoll, this.lastRoll - deltaRoll, this.lastRoll + deltaRoll)`
- **ctor** `clampRotation(turnYaw, maxRotationAngle)`
- **ctor** `clampRotation(turnPitch, maxRotationAngle)`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `void clearOverrides()`  
  _public_
- **ctor** `clearPitch()`
- **ctor** `clearYaw()`
- **ctor** `computeMaxSpeedFromPitch(pitch)`
- **method** `double computeMaxSpeedFromPitch(double pitch)`  
  _protected_
- **method** `double computeMove(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull Steering steering, double dt, @Nonnull Vector3d translation, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `void constrainRotations(Role role, TransformComponent transform)`  
  _public_
- **method** `void dampForceVelocity(@Nonnull Vector3d forceVelocity, double forceVelocityDamping, double interval, ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `doMove(ref, probeMoveData.probePosition, probeMoveData.probeDirection, this.probeMoveProbe, probeMoveData, componentAccessor)`
- **method** `double doMove(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d position, @Nonnull Vector3d translation, @Nonnull PositionProbeAir moveProbe, @Nullable ProbeMoveData probeMoveData, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `dumpCollisionResults()`
- **method** `boolean estimateVelocity(Steering steering, @Nonnull Vector3d velocityOut)`  
  _public_
- **method** `double executeMove(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Vector3d translation, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `findCollisions(this.collisionBoundingBox, position, translation, this.collisionResult, componentAccessor)`
- **ctor** `floor(y)`
- **ctor** `for(int i = 0; i < this.appliedVelocities.size()`
- **ctor** `get(i)`
- **ctor** `get()`
- **ctor** `getAcceleration()`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **method** `double getCurrentMaxBodyRotationSpeed()`  
  _public_
- **method** `double getCurrentSpeed()`  
  _public_
- **method** `double getCurrentTurnRadius()`  
  _public_
- **method** `double getDampingDeceleration()`  
  _public_
- **ctor** `getDeceleration()`
- **ctor** `getDesiredAltitudeWeight()`
- **method** `double getDesiredAltitudeWeight()`  
  _public_
- **method** `MotionController.VerticalRange getDesiredVerticalRange(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getFastFlyThreshold()`
- **ctor** `getFirstBlockCollision()`
- **method** `double getHeightOverGround()`  
  _public_
- **ctor** `getHeightOverGround()`
- **ctor** `getMaxClimbAngle()`
- **method** `float getMaxClimbAngle()`  
  _public_
- **ctor** `getMaxClimbSpeed()`
- **ctor** `getMaxFallSpeed()`
- **ctor** `getMaxHeightOverGround(builderSupport)`
- **method** `double getMaximumSpeed()`  
  _public_
- **ctor** `getMaxRollAngle()`
- **ctor** `getMaxRollSpeed()`
- **ctor** `getMaxSinkAngle()`
- **method** `float getMaxSinkAngle()`  
  _public_
- **ctor** `getMaxSinkSpeed()`
- **ctor** `getMaxSinkSpeedFluid()`
- **ctor** `getMaxTurnSpeed()`
- **ctor** `getMinAirSpeed()`
- **ctor** `getMinHeightOverGround(builderSupport)`
- **method** `double getMinSpeedAfterForceSquared()`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getRollDamping()`
- **ctor** `getSpeed()`
- **ctor** `getStore()`
- **method** `String getType()`  
  _public_
- **method** `double getWanderVerticalMovementRatio()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `getY()`
- **ctor** `gravityDrag(this.lastVelocity.y, this.gravity, dt, maxFallSpeed)`
- **ctor** `headingFromDirection(dirX, dirZ)`
- **ctor** `if(dotXZ >= 1.0E-12D)`
- **ctor** `if(steeringSpeed == 0.0D)`
- **ctor** `if(onGround)`
- **ctor** `if(diffSpeed * diffSpeed < scale)`
- **ctor** `if(translation.x * translation.x + translation.z * translation.z > 1.0E-6D)`
- **ctor** `if(ix == this.lastVerticalPositionX && iz == this.lastVerticalPositionZ)`
- **ctor** `if(chunkColumnComponent == null || blockChunkComponent == null)`
- **ctor** `if(this.desiredAltitudeOverride != null)`
- **ctor** `if(minY > maxY)`
- **ctor** `if(this.debugModeMove)`
- **ctor** `if(!probeOnly)`
- **ctor** `if(this.debugModeBlockCollisions)`
- **ctor** `if(this.debugModeBlockCollisions)`
- **ctor** `if(this.debugModeCollisions)`
- **ctor** `if(collision == null)`
- **ctor** `if(this.debugModeMove)`
- **ctor** `if(this.debugModeMove)`
- **ctor** `if(this.debugModeMove)`
- **ctor** `if(!probeOnly)`
- **method** `else if(saveSegments)`
- **ctor** `if(collision == null)`
- **ctor** `if(scale < 1.0D)`
- **method** `new IllegalStateException("Invalid position")`
- **method** `new IllegalStateException("Invalid position")`
- **method** `new IllegalStateException("Invalid position")`
- **method** `boolean inAir()`  
  _public_
- **ctor** `indexChunkFromBlock(ix, iz)`
- **method** `boolean inWater()`  
  _public_
- **method** `boolean is2D()`  
  _public_
- **ctor** `isAutoLevel()`
- **method** `boolean isFastMotionKind(double speed)`  
  _public_
- **method** `boolean isHorizontalIdle(double speed)`  
  _public_
- **ctor** `isInWater()`
- **ctor** `isOnGround()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `max(this.minAirSpeed, this.lastSpeed - this.deceleration * dt)`
- **ctor** `min(below + maxHeightOverGround, above)`
- **ctor** `minValue(this.maxHorizontalSpeed, this.maxSinkSpeed, this.maxClimbSpeed)`
- **method** `public MotionControllerFly(@Nonnull BuilderSupport builderSupport, @Nonnull BuilderMotionControllerFly builder)`
- **ctor** `normalize()`
- **ctor** `normalizeAngle(yaw + turnYaw)`
- **ctor** `normalizeTurnAngle(pitch + turnPitch)`
- **ctor** `onGround()`
- **ctor** `onGround()`
- **method** `boolean onGround()`  
  _public_
- **method** `new PositionProbeAir()`
- **method** `new PositionProbeAir()`
- **method** `double probeMove(@Nonnull Ref<EntityStore> ref, @Nonnull ProbeMoveData probeMoveData, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `probePosition(ref, this.collisionBoundingBox, this.position, this.collisionResult, componentAccessor)`
- **ctor** `processTriggers(ref, this.collisionResult, distanceFactor, componentAccessor)`
- **ctor** `saveMotionKind()`
- **ctor** `scale(dt)`
- **ctor** `scale(steeringSpeed * this.effectHorizontalSpeedMultiplier)`
- **ctor** `scale(dt)`
- **ctor** `scale(dt)`
- **ctor** `scale(scale)`
- **ctor** `setCollisionByMaterial(canAct ? 6 : 4)`
- **method** `void setDesiredAltitudeOverride(double[] desiredAltitudeOverride)`  
  _public_
- **ctor** `setDirectionFromTranslation(steering, translation)`
- **method** `void setDirectionFromTranslation(@Nonnull Steering steering, @Nonnull Vector3d translation)`  
  _private_
- **ctor** `setLogger(LOGGER)`
- **ctor** `setLogger(null)`
- **ctor** `setMotionKind(MotionKind.STANDING)`
- **ctor** `setMotionKind(MotionKind.DROPPING)`
- **ctor** `setPitch(newPitch)`
- **ctor** `setRoll(constrainedRoll)`
- **ctor** `setYaw(newYaw)`
- **method** `boolean shouldAlwaysUseGroundResistance()`  
  _protected_
- **method** `boolean shouldDampenAppliedVelocitiesY()`  
  _protected_
- **ctor** `sin(this.maxClimbAngle)`
- **ctor** `sin(this.maxSinkAngle)`
- **ctor** `sin(maxRollTurnAngle)`
- **ctor** `sin(pitch)`
- **method** `void spawned()`  
  _public_
- **ctor** `sqrt(mX * mX + mZ * mZ)`
- **ctor** `sqrt(scale / diffSpeed)`
- **ctor** `sqrt(1.0D - sinePitch * sinePitch)`
- **ctor** `sqrt(c * c + s * s)`
- **method** `void takeOff(@Nonnull Ref<EntityStore> ref, double speed, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `turnAngle(yaw, expYaw)`
- **ctor** `turnAngle(pitch, expPitch)`
- **method** `new Vector3d()`
- **ctor** `vectorFromAngles(newYaw, newPitch, translation)`
- **ctor** `VerticalRange()`
- **ctor** `waypointDistance(probeMoveData.initialPosition, position)`

