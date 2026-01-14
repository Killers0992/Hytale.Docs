# server/npc/movement/controllers/MotionControllerBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/controllers/MotionControllerBase.java`

## Types

### class `MotionControllerBase`

```java
abstract class MotionControllerBase implements MotionController
```

#### Fields

- `Vector3d appliedForce`  
  _final_
- `List<AppliedVelocity> appliedVelocities`  
  _final_
- `Vector3d beforeTriggerForce`  
  _final_
- `Vector3d beforeTriggerPosition`  
  _final_
- `double BISECT_DIST`  
  _final_
- `Vector3d bisectInvalidPosition`  
  _final_
- `Vector3d bisectValidPosition`  
  _final_
- `double blendHeading`  
  _protected_
- `Vector3d blendHeadingPosition`  
  _protected_
- `double blendLevelAtTargetPosition`  
  _protected_
- `RotationTuple blockRotation`
- `int blockX`
- `int blockY`
- `int blockZ`
- `float bodyPitch`
- `Vector3f bodyRotation`
- `Vector3f bodyRotation`
- `Vector3f bodyRotation`
- `float bodyTurnAngle`
- `boolean cachedMovementBlocked`  
  _protected_
- `boolean canClear`  
  _protected_
- `BlockCollisionData cd`
- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `double clientTps`
- `double clientTps`
- `Box collisionBoundingBox`  
  _final_
- `CollisionResult collisionResult`  
  _final_
- `Vector3d componentSelector`  
  _final_
- `CollisionModuleConfig config`
- `VelocityConfig config`  
  _final_
- `int count`
- `float currentBodyYaw`
- `float currentPitch`
- `float currentYaw`
- `Damage damage`
- `int damageToEntity`
- `boolean dampenY`
- `boolean DEBUG_APPLIED_FORCES`  
  _final_
- `boolean debugModeBlockCollisions`  
  _protected_
- `boolean debugModeCollisions`  
  _protected_
- `boolean debugModeMove`  
  _protected_
- `boolean debugModeOverlaps`  
  _protected_
- `boolean debugModeProbeBlockCollisions`  
  _protected_
- `boolean debugModeSteer`  
  _protected_
- `boolean debugModeValidateMath`  
  _protected_
- `boolean debugModeValidatePositions`  
  _protected_
- `double DEFAULT_BLOCK_DRAG`  
  _final_
- `return defaultValue`
- `double distance`
- `double DOT_PRODUCT_EPSILON`  
  _final_
- `double drag`
- `.4f dt`
- `double dx`
- `double dx`
- `double dx`
- `double dy`
- `double dy`
- `double dz`
- `double dz`
- `double dz`
- `double effectHorizontalSpeedMultiplier`  
  _protected_
- `boolean enableBlockDamage`  
  _protected_
- `boolean enableTriggers`  
  _protected_
- `NPCEntity entity`  
  _final_
- `AppliedVelocity entry`
- `float epsilonAngle`  
  _final_
- `double epsilonSpeed`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `boolean fastMotionKind`  
  _protected_
- `double fastMotionThreshold`  
  _final_
- `double fastMotionThresholdRange`  
  _final_
- `double FILTER_COEFFICIENT`  
  _final_
- `int fluidId`
- `double FORCE_SCALE`  
  _final_
- `Vector3d forceVelocity`  
  _final_
- `double forceVelocityDamping`  
  _final_
- `double gravity`  
  _protected_
- `boolean hasHeadSteering`
- `boolean hasHeadSteering`
- `boolean haveBlendHeadingPosition`  
  _protected_
- `boolean havePreciseMovementTarget`  
  _protected_
- `Vector3f headRotation`
- `Vector3f headRotation`
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `HeadRotation headRotationComponent`
- `HeadRotation headRotationComponent`
- `CameraSettings headRotationRestrictions`
- `CameraSettings headRotationRestrictions`
- `String hitboxName`
- `boolean horizontalIdleKind`  
  _protected_
- `double horizontalSpeed`
- `double horzMul`
- `int i`
- `int i`
- `boolean idleMotionKind`  
  _protected_
- `boolean ignoreDamping`  
  _protected_
- `double inertia`  
  _protected_
- `float initialBodyYaw`
- `float initialBodyYaw`
- `InteractionManager interactionManager`
- `InteractionManager interactionManagerComponent`
- `return interval`
- `double invalidDistance`
- `double invalidWeight`
- `boolean isAvoidingBlockDamage`  
  _protected_
- `boolean isBlendingHeading`  
  _protected_
- `boolean isObstructed`  
  _protected_
- `boolean isReceivingBlockDamage`  
  _protected_
- `boolean isRelaxedMoveConstraints`  
  _protected_
- `boolean isValid`
- `return isValid`
- `double knockbackScale`  
  _protected_
- `double l`
- `boolean lastFastMotion`
- `MotionKind lastMovementStateUpdatedMotionKind`  
  _protected_
- `Vector3d lastValidPosition`  
  _final_
- `float len`
- `HytaleLogger LOGGER`  
  _final_
- `String materialName`
- `float maxBodyRotation`
- `float maxHeadRotation`
- `float maxHeadRotationSpeed`  
  _final_
- `double maxHorizontalSpeed`  
  _final_
- `ModelComponent modelComponent`
- `ModelComponent modelComponent`
- `CollisionModule module`
- `MotionKind motionKind`  
  _protected_
- `Boolean movementBlocked`
- `MovementEffects movementEffects`
- `MovementSettings movementSettings`  
  _protected_
- `double movementThresholdSquared`
- `double moveSpeed`  
  _protected_
- `float mul`
- `float mul`
- `NavState navState`  
  _protected_
- `return newMinRange`
- `double newValue`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `float pitch`  
  _private_
- `float pitchOffset`
- `Rangef pitchRange`
- `Vector3d planarComponentSelector`  
  _final_
- `Vector3d position`  
  _final_
- `Vector3d position`
- `Vector3d preciseMovementTarget`  
  _protected_
- `MotionKind previousMotionKind`  
  _protected_
- `double previousSpeed`  
  _protected_
- `boolean processTriggersHasMoved`  
  _private_
- `double rate`
- `double rate`
- `boolean recomputePath`  
  _protected_
- `boolean requiresDepthProbing`  
  _protected_
- `boolean requiresPreciseMovement`  
  _protected_
- `float resistance`
- `double resistanceScale`
- `Role role`  
  _protected_
- `float roll`  
  _private_
- `String rotation`
- `boolean saveDebugModeOverlaps`
- `double scale`
- `int serverTps`
- `int serverTps`
- `String slideString`
- `double speed`
- `double st`
- `return st`
- `s start`
- `double t`
- `float targetBodyYaw`
- `double targetDeltaSquared`  
  _protected_
- `float targetPitch`
- `float targetYaw`
- `double throttleDuration`  
  _protected_
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `Vector3d translation`  
  _final_
- `return true`
- `float turnAngle`
- `float turnAngle`
- `String type`  
  _final_
- `String typeName`
- `boolean useGroundResistance`
- `double v`
- `double validDistance`
- `return validDistance`
- `double validWeight`
- `Vector3d velocity`  
  _final_
- `float velocityEpsilon`
- `World world`
- `World world`
- `World world`
- `World world`
- `Vector3d worldAntiNormal`  
  _final_
- `WorldChunk worldChunkComponent`
- `Vector3d worldNormal`  
  _final_
- `float yaw`  
  _private_
- `s yaw`
- `Rangef yawRange`

#### Methods / Constructors

- **method** `void activate()`  
  _public_
- **ctor** `add(force.x * scale * horzMul, force.y * scale, force.z * scale * horzMul)`
- **method** `void addForce(@Nonnull Vector3d force, VelocityConfig velocityConfig)`  
  _public_
- **ctor** `adjustReadPosition(ref, componentAccessor)`
- **method** `void adjustReadPosition(Ref<EntityStore> ref, ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `adjustWritePosition(ref, dt, componentAccessor)`
- **method** `void adjustWritePosition(Ref<EntityStore> ref, double dt, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `public AppliedVelocity(Vector3d velocity, VelocityConfig config)`
- **ctor** `apply(values, GameMode.Adventure)`
- **ctor** `assign(boundingBox)`
- **ctor** `assign(0.0D)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(validPosition)`
- **ctor** `assign(invalidPosition)`
- **ctor** `assign(result)`
- **ctor** `assign(result)`
- **ctor** `assign(this.bisectValidPosition)`
- **ctor** `assign(this.forceVelocity)`
- **ctor** `assign(velocity)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(this.position)`
- **ctor** `assign(componentSelector)`
- **ctor** `assign(positionHint)`
- **ctor** `assign(targetPosition)`
- **method** `void beforeInstructionMotion(double physicsTickDuration)`  
  _public_
- **method** `void beforeInstructionSensorsAndActions(double physicsTickDuration)`  
  _public_
- **method** `double bisect(@Nonnull Vector3d validPosition, @Nonnull Vector3d invalidPosition, @Nonnull T t, @Nonnull BiPredicate<T, Vector3d> validate, @Nonnull Vector3d result)`
- **method** `return bisect(validPosition, invalidPosition, t, validate, 0.05D, result)`
- **method** `double bisect(@Nonnull Vector3d validPosition, @Nonnull Vector3d invalidPosition, @Nonnull T t, @Nonnull BiPredicate<T, Vector3d> validate, double maxDistance, @Nonnull Vector3d result)`
- **ctor** `blendBodyYaw(ref, yawOffset, maxBodyRotation, componentAccessor)`
- **ctor** `blendBodyYaw(ref, yawOffset, maxBodyRotation, componentAccessor)`
- **method** `float blendBodyYaw(@Nonnull Ref<EntityStore> ref, float yawOffset, float maxBodyRotation, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `booleanValue()`
- **method** `new Box()`
- **ctor** `calculatePitch(ref, bodySteering, headSteering, maxHeadRotation, componentAccessor)`
- **method** `void calculatePitch(@Nonnull Ref<EntityStore> ref, @Nonnull Steering bodySteering, @Nonnull Steering headSteering, float maxHeadRotation, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `calculateRoll(bodySteering, headSteering)`
- **method** `void calculateRoll(@Nonnull Steering bodySteering, @Nonnull Steering headSteering)`  
  _protected_
- **ctor** `calculateYaw(ref, bodySteering, headSteering, maxHeadRotation, maxBodyRotation, componentAccessor)`
- **method** `void calculateYaw(@Nonnull Ref<EntityStore> ref, @Nonnull Steering bodySteering, @Nonnull Steering headSteering, float maxHeadRotation, float maxBodyRotation, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `boolean canAct(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `clear()`
- **ctor** `clearBlendHeading()`
- **method** `void clearBlendHeading()`  
  _public_
- **method** `void clearForce()`  
  _public_
- **ctor** `clearRequireDepthProbing()`
- **method** `void clearRequireDepthProbing()`  
  _public_
- **ctor** `clearRequirePreciseMovement()`
- **method** `void clearRequirePreciseMovement()`  
  _public_
- **method** `new CollisionResult()`
- **ctor** `computeMove(ref, role, bodySteering, interval, this.translation, componentAccessor)`
- **method** `double computeMove(@Nonnull Ref<EntityStore> paramRef, @Nonnull Role paramRole, Steering paramSteering, double paramDouble, Vector3d paramVector3d, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`  
  _abstract_
- **ctor** `convertToNewRange(horizontalSpeed, this.movementSettings.airDragMinSpeed, this.movementSettings.airDragMaxSpeed, this.movementSettings.airDragMin, this.movementSettings.airDragMax)`
- **method** `double convertToNewRange(double value, double oldMinRange, double oldMaxRange, double newMinRange, double newMaxRange)`  
  _static_
- **method** `new Damage(Damage.NULL_SOURCE, DamageCause.ENVIRONMENT, damageToEntity)`
- **ctor** `dampForceVelocity(this.forceVelocity, this.forceVelocityDamping, interval, componentAccessor)`
- **method** `void dampForceVelocity(@Nonnull Vector3d forceVelocity, double forceVelocityDamping, double interval, ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `void deactivate()`  
  _public_
- **method** `void dumpCollisionResults()`  
  _protected_
- **method** `void enableHeadingBlending(double heading, @Nullable Vector3d targetPosition, double blendLevel)`  
  _public_
- **method** `void enableHeadingBlending()`  
  _public_
- **ctor** `equals(Vector3d.ZERO)`
- **ctor** `executeDamage(ref, componentAccessor, damage)`
- **ctor** `executeMove(ref, role, interval, this.translation, componentAccessor)`
- **method** `double executeMove(@Nonnull Ref<EntityStore> paramRef, @Nonnull Role paramRole, double paramDouble, Vector3d paramVector3d, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`  
  _abstract_
- **ctor** `for(int i = 0; i < this.appliedVelocities.size()`
- **ctor** `for(int i = 0; i < this.collisionResult.getBlockCollisionCount()`
- **method** `void forceVelocity(@Nonnull Vector3d velocity, @Nullable VelocityConfig velocityConfig, boolean ignoreDamping)`  
  _public_
- **ctor** `get(i)`
- **ctor** `get(cd.rotation)`
- **ctor** `get()`
- **ctor** `getAirResistance()`
- **ctor** `getAirResistanceMax()`
- **ctor** `getAngleRange()`
- **ctor** `getAngleRange()`
- **ctor** `getBlockCollision(i)`
- **ctor** `getCamera()`
- **ctor** `getCamera()`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **method** `Vector3d getComponentSelector()`  
  _public_
- **ctor** `getConfig()`
- **ctor** `getCurrentHorizontalSpeedMultiplier(ref, componentAccessor)`
- **ctor** `getEntity()`
- **ctor** `getEpsilonAngle()`
- **method** `float getEpsilonAngle()`  
  _public_
- **ctor** `getEpsilonSpeed()`
- **method** `double getEpsilonSpeed()`  
  _public_
- **ctor** `getFastHorizontalThreshold(builderSupport)`
- **ctor** `getFastHorizontalThresholdRange()`
- **ctor** `getFluidId(blockX, blockY, blockZ)`
- **method** `Vector3d getForce()`  
  _public_
- **ctor** `getForceVelocityDamping()`
- **method** `double getGravity()`  
  _public_
- **ctor** `getGroundResistance()`
- **ctor** `getGroundResistanceMax()`
- **method** `int getInvalidOverlapMaterials()`  
  _public_
- **ctor** `getLogger()`
- **ctor** `getMaxHeadRotationSpeed(builderSupport)`
- **ctor** `getMaxHorizontalSpeed(builderSupport)`
- **ctor** `getMotionKind()`
- **method** `MotionKind getMotionKind()`  
  _public_
- **ctor** `getMovementEffects()`
- **method** `NavState getNavState()`  
  _public_
- **ctor** `getPitch()`
- **method** `float getPitch()`  
  _public_
- **ctor** `getPitch()`
- **ctor** `getPitch()`
- **ctor** `getPitch()`
- **method** `Vector3d getPlanarComponentSelector()`  
  _public_
- **ctor** `getPosition()`
- **method** `Role getRole()`  
  _public_
- **ctor** `getRoll()`
- **method** `float getRoll()`  
  _public_
- **ctor** `getRoll()`
- **ctor** `getRotation()`
- **ctor** `getRotation()`
- **ctor** `getRotation()`
- **ctor** `getRotation()`
- **ctor** `getRotation()`
- **ctor** `getRotation()`
- **method** `double getTargetDeltaSquared()`  
  _public_
- **ctor** `getThreshold()`
- **ctor** `getThreshold()`
- **method** `double getThrottleDuration()`  
  _public_
- **ctor** `getTps()`
- **ctor** `getTps()`
- **ctor** `getType()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **method** `Vector3d getWorldAntiNormal()`  
  _public_
- **method** `Vector3d getWorldNormal()`  
  _public_
- **ctor** `getY()`
- **method** `float getYaw()`  
  _public_
- **ctor** `getYaw()`
- **ctor** `getYaw()`
- **ctor** `getYaw()`
- **ctor** `getYaw()`
- **ctor** `hasPitch()`
- **ctor** `hasYaw()`
- **ctor** `headingFromDirection(this.translation.x, this.translation.z)`
- **ctor** `if(this.motionKind != this.lastMovementStateUpdatedMotionKind || lastFastMotion != this.fastMotionKind || movementStates.idle != this.idleMotionKind || movementStates.horizontalIdle != this.horizontalIdleKind)`
- **ctor** `if(this.debugModeSteer)`
- **ctor** `if(this.debugModeValidateMath)`
- **ctor** `if(useGroundResistance)`
- **ctor** `if(max >= 0.0F)`
- **ctor** `if(dampenY)`
- **ctor** `if(hasHeadSteering)`
- **ctor** `if(yawOffset > yawMax)`
- **method** `else if(yawOffset < yawMin)`
- **ctor** `if(hasHeadSteering)`
- **ctor** `if(pitchOffset > pitchMax)`
- **method** `else if(pitchOffset < pitchMin)`
- **ctor** `if(this.motionKind != MotionKind.FLYING)`
- **ctor** `if(interactionManager != null)`
- **ctor** `if(!SplitVelocity.SHOULD_MODIFY_VELOCITY && velocityConfig != null)`
- **ctor** `if(!SplitVelocity.SHOULD_MODIFY_VELOCITY && velocityConfig != null)`
- **ctor** `if(this.collisionResult.isSliding)`
- **ctor** `if(cd.blockType != null)`
- **ctor** `if(!this.enableTriggers && !this.enableBlockDamage)`
- **ctor** `if(count == 0)`
- **ctor** `if(this.enableTriggers)`
- **ctor** `if(this.enableBlockDamage && damageToEntity > 0)`
- **ctor** `if(this.enableTriggers)`
- **method** `boolean isAlive(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `boolean isAvoidingBlockDamage()`  
  _public_
- **method** `boolean isDebugMode(RoleDebugFlags mode)`  
  _protected_
- **ctor** `isDebugMode(RoleDebugFlags.MotionControllerSteer)`
- **ctor** `isDebugMode(RoleDebugFlags.MotionControllerMove)`
- **ctor** `isDebugMode(RoleDebugFlags.Collisions)`
- **ctor** `isDebugMode(RoleDebugFlags.BlockCollisions)`
- **ctor** `isDebugMode(RoleDebugFlags.ProbeBlockCollisions)`
- **ctor** `isDebugMode(RoleDebugFlags.ValidatePositions)`
- **ctor** `isDebugMode(RoleDebugFlags.Overlaps)`
- **ctor** `isDebugMode(RoleDebugFlags.ValidateMath)`
- **ctor** `isDumpInvalidBlocks()`
- **ctor** `isFastMotionKind(speed)`
- **method** `boolean isFastMotionKind(double paramDouble)`  
  _abstract_
- **method** `boolean isForceRecomputePath()`  
  _public_
- **ctor** `isHorizontalIdle(speed)`
- **method** `boolean isHorizontalIdle(double speed)`  
  _public_
- **method** `boolean isInProgress()`  
  _public_
- **ctor** `isMovementBlocked(ref, componentAccessor)`
- **method** `boolean isMovementBlocked(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean isObstructed()`  
  _public_
- **ctor** `isOnGround()`
- **method** `boolean isProcessTriggersHasMoved()`  
  _public_
- **method** `boolean isRelaxedMoveConstraints()`  
  _public_
- **method** `boolean isRequiresDepthProbing()`  
  _public_
- **method** `boolean isRequiresPreciseMovement()`  
  _public_
- **method** `boolean isValidPosition(@Nonnull Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `return isValidPosition(position, this.collisionResult, componentAccessor)`
- **method** `boolean isValidPosition(@Nonnull Vector3d position, @Nonnull CollisionResult collisionResult, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `length()`
- **method** `new MatchException(null, null)`
- **ctor** `max(inertia, 1.0E-4D)`
- **ctor** `max(0.0D, knockbackScale)`
- **method** `public MotionControllerBase(@Nonnull BuilderSupport builderSupport, @Nonnull BuilderMotionControllerBase builder)`
- **method** `void moveEntity(@Nonnull Ref<EntityStore> ref, double dt, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `moveEntity(ref, interval, componentAccessor)`
- **ctor** `moveEntity(ref, 0.0D, componentAccessor)`
- **ctor** `moveTo(ref, this.position.x, this.position.y, this.position.z, componentAccessor)`
- **method** `new ObjectArrayList()`
- **ctor** `pitchFromDirection(this.translation.x, this.translation.y, this.translation.z)`
- **ctor** `postExecuteMove()`
- **method** `void postExecuteMove()`  
  _protected_
- **ctor** `postReadPosition(ref, componentAccessor)`
- **method** `void postReadPosition(Ref<EntityStore> ref, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `pow(resistance, rate)`
- **ctor** `pow(drag, rate)`
- **method** `double probeMove(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d position, @Nonnull Vector3d direction, @Nonnull ProbeMoveData probeMoveData, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `return probeMove(ref, probeMoveData, componentAccessor)`
- **method** `void processTriggers(@Nonnull Ref<EntityStore> ref, @Nonnull CollisionResult collisionResult, double t, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `pruneTriggerBlocks(t)`
- **method** `void readEntityPosition(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `readEntityPosition(ref, componentAccessor)`
- **ctor** `readEntityPosition(ref, componentAccessor)`
- **method** `void requireDepthProbing()`  
  _public_
- **ctor** `requireNonNull(boundingBox, "updateModelParameters: MotionController needs a bounding box")`
- **method** `void requirePreciseMovement(@Nullable Vector3d positionHint)`  
  _public_
- **ctor** `resetNavState()`
- **ctor** `resetNavState()`
- **method** `void resetNavState()`  
  _public_
- **ctor** `resetObstructedFlags()`
- **method** `void resetObstructedFlags()`  
  _public_
- **ctor** `return(fluidId != 0)`
- **ctor** `return(speed == 0.0D)`
- **method** `void saveMotionKind()`  
  _protected_
- **ctor** `setAvoidingBlockDamage(!this.isReceivingBlockDamage)`
- **method** `void setAvoidingBlockDamage(boolean avoid)`  
  _public_
- **method** `void setComponentSelector(@Nonnull Vector3d componentSelector)`  
  _public_
- **ctor** `setDirection(direction)`
- **ctor** `setDumpInvalidBlocks(this.debugModeOverlaps)`
- **ctor** `setDumpInvalidBlocks(saveDebugModeOverlaps)`
- **method** `void setEnableBlockDamage(boolean enableBlockDamage)`  
  _public_
- **method** `void setEnableTriggers(boolean enableTriggers)`  
  _public_
- **method** `void setForceRecomputePath(boolean recomputePath)`  
  _public_
- **ctor** `setGravity(10.0D)`
- **method** `void setGravity(double gravity)`  
  _public_
- **ctor** `setInertia(1.0D)`
- **method** `void setInertia(double inertia)`  
  _public_
- **ctor** `setKnockbackScale(1.0D)`
- **method** `void setKnockbackScale(double knockbackScale)`  
  _public_
- **method** `void setMotionKind(MotionKind motionKind)`  
  _public_
- **method** `void setNavState(NavState navState, double throttleDuration, double targetDeltaSquared)`  
  _public_
- **ctor** `setPitch(this.pitch)`
- **ctor** `setPitch(this.pitch)`
- **ctor** `setRelaxedMoveConstraints(false)`
- **method** `void setRelaxedMoveConstraints(boolean relax)`  
  _public_
- **method** `void setRole(Role role)`  
  _public_
- **ctor** `setRoll(this.roll)`
- **ctor** `setRoll(this.roll)`
- **ctor** `setYaw(this.yaw)`
- **ctor** `setYaw(this.yaw)`
- **method** `boolean shouldAlwaysUseGroundResistance()`  
  _protected_
- **ctor** `shouldDampenAppliedVelocitiesY()`
- **method** `boolean shouldDampenAppliedVelocitiesY()`  
  _protected_
- **ctor** `size()`
- **ctor** `sqrt(dx * dx + dz * dz)`
- **ctor** `sqrt(forceVelocity.x * forceVelocity.x + forceVelocity.z * forceVelocity.z)`
- **ctor** `squaredLength()`
- **method** `boolean standingOnBlockOfType(int blockSet)`  
  _public_
- **method** `double steer(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull Steering bodySteering, @Nonnull Steering headSteering, double interval, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `steer0(ref, role, bodySteering, headSteering, interval, componentAccessor)`
- **method** `return steer0(ref, role, bodySteering, headSteering, interval, componentAccessor)`
- **method** `double steer0(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull Steering bodySteering, @Nonnull Steering headSteering, double interval, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `switch(this.motionKind)`
- **method** `boolean switchedToMotionKind(MotionKind motionKind)`  
  _protected_
- **method** `boolean touchesWater(boolean defaultValue, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `touchesWater(movementStates.inFluid, componentAccessor)`
- **method** `boolean translateToAccessiblePosition(Vector3d position, Box boundingBox, double minYValue, double maxYValue, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `updateAscendingStates(ref, movementStates, this.fastMotionKind, this.horizontalIdleKind, componentAccessor)`
- **method** `void updateAscendingStates(@Nonnull Ref<EntityStore> ref, @Nonnull MovementStates movementStates, boolean fastMotionKind, boolean horizontalIdleKind, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `void updateDescendingStates(@Nonnull Ref<EntityStore> ref, @Nonnull MovementStates movementStates, boolean fastMotionKind, boolean hovering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `updateDroppingStates(movementStates)`
- **method** `void updateDroppingStates(@Nonnull MovementStates movementStates)`  
  _protected_
- **ctor** `updateFlyingStates(movementStates, this.idleMotionKind, this.fastMotionKind)`
- **method** `void updateFlyingStates(@Nonnull MovementStates movementStates, boolean idle, boolean fastMotionKind)`  
  _protected_
- **method** `void updateModelParameters(Ref<EntityStore> ref, Model model, @Nonnull Box boundingBox, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void updateMovementState(@Nonnull Ref<EntityStore> ref, @Nonnull MovementStates movementStates, @Nonnull Steering steering, @Nonnull Vector3d velocity, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `updateMovingStates(ref, movementStates, this.fastMotionKind, componentAccessor)`
- **method** `void updateMovingStates(@Nonnull Ref<EntityStore> ref, @Nonnull MovementStates movementStates, boolean fastMotionKind, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `updateMovingStates(ref, movementStates, fastMotionKind, componentAccessor)`
- **ctor** `updateMovingStates(ref, movementStates, fastMotionKind, componentAccessor)`
- **method** `void updatePhysicsValues(PhysicsValues values)`  
  _public_
- **method** `void updateStandingStates(@Nonnull MovementStates movementStates, @Nonnull MotionKind motionKind, boolean hovering)`  
  _protected_
- **ctor** `updateSwimmingStates(movementStates, this.idleMotionKind, this.fastMotionKind, this.horizontalIdleKind)`
- **ctor** `updateSwimmingStates(movementStates, false, true, false)`
- **method** `void updateSwimmingStates(@Nonnull MovementStates movementStates, boolean idle, boolean fastMotionKind, boolean horizontalIdleKind)`  
  _protected_
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d(1.0D, 0.0D, 1.0D)`
- **method** `new Vector3d(1.0D, 0.0D, 1.0D)`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **ctor** `waypointDistance(Vector3d.ZERO, velocity)`
- **method** `double waypointDistance(@Nonnull Vector3d p, @Nonnull Vector3d q)`  
  _public_
- **method** `double waypointDistance(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d p, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `double waypointDistanceSquared(@Nonnull Vector3d p, @Nonnull Vector3d q)`  
  _public_
- **method** `double waypointDistanceSquared(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d p, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean willReceiveBlockDamage()`  
  _public_
- **ctor** `wrapAngle(this.yaw + yawOffset)`
- **ctor** `wrapAngle(this.yaw + bodyTurnAngle)`

### class `AppliedVelocity`

```java
static class AppliedVelocity
```

#### Fields

- `boolean canClear`  
  _protected_
- `VelocityConfig config`  
  _final_
- `Vector3d velocity`  
  _final_

#### Methods / Constructors

- **method** `public AppliedVelocity(Vector3d velocity, VelocityConfig config)`

