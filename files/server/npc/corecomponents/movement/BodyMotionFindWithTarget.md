# server/npc/corecomponents/movement/BodyMotionFindWithTarget.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/movement/BodyMotionFindWithTarget.java`

## Types

### class `BodyMotionFindWithTarget`

```java
abstract class BodyMotionFindWithTarget extends BodyMotionFindBase<AStarWithTarget> /* */
```

#### Fields

- `boolean adjustRangeByHitboxSize`  
  _final_
- `BoundingBox boundingBoxComponent`
- `Vector3d coneDirection`  
  _final_
- `Vector3d conePosition`  
  _final_
- `float cosHalfRecomputeConeAngle`  
  _final_
- `float cosine`
- `double distanceSquared`
- `Entity entity`
- `return false`
- `return false`
- `return false`
- `boolean haveAccessibleTargetPosition`  
  _private_
- `boolean haveValidTargetPosition`  
  _private_
- `Vector3d lastAccessibleTargetPosition`  
  _final_
- `boolean lastAccessibleTargetPositionIsCurrent`  
  _private_
- `Vector3d lastPathedPosition`  
  _final_
- `Vector3d lastTargetPosition`  
  _final_
- `double minMoveDistanceRecompute`  
  _final_
- `double minMoveDistanceRecomputeSquared`  
  _final_
- `double minMoveDistanceReproject`  
  _final_
- `double minMoveDistanceReprojectSquared`  
  _final_
- `double minMoveDistanceWait`  
  _final_
- `double minMoveDistanceWaitSquared`  
  _final_
- `MovementStatesComponent movementStatesComponent`
- `NPCEntity npcEntityComponent`
- `String other`  
  _protected_
- `IPositionProvider positionProvider`
- `String self`  
  _protected_
- `Box selfBoundingBox`  
  _protected_
- `Box targetBoundingBox`  
  _protected_
- `BoundingBox targetEntityBoundingBoxComponent`
- `Ref<EntityStore> targetEntityReference`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `boolean waitForTargetMovement`  
  _protected_

#### Methods / Constructors

- **method** `void activate(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `activate(ref, role, componentAccessor)`
- **ctor** `assign(Double.MIN_VALUE, Double.MIN_VALUE, Double.MIN_VALUE)`
- **ctor** `assign(this.lastTargetPosition)`
- **ctor** `assign(position)`
- **ctor** `assign(this.lastTargetPosition)`
- **method** `public BodyMotionFindWithTarget(@Nonnull BuilderBodyMotionFindWithTarget builderMotionFindWithTarget, @Nonnull BuilderSupport support)`
- **method** `boolean canComputeMotion(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider infoProvider, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void decorateDebugString(@Nonnull StringBuilder dbgString)`  
  _protected_
- **ctor** `distanceSquaredTo(this.lastPathedPosition)`
- **method** `void forceRecomputePath(MotionController activeMotionController)`  
  _public_
- **ctor** `forceRecomputePath(activeMotionController)`
- **ctor** `getBoundingBox()`
- **ctor** `getBoundingBox()`
- **method** `Vector3d getLastAccessibleTargetPosition(@Nonnull MotionController motionController, boolean approximate, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `Vector3d getLastTargetPosition()`  
  _protected_
- **ctor** `getMinMoveDistanceRecompute(support)`
- **ctor** `getMinMoveDistanceReproject(support)`
- **ctor** `getMinMoveDistanceWait(support)`
- **ctor** `getPositionProvider()`
- **ctor** `getRoleName()`
- **ctor** `getTarget()`
- **ctor** `if(targetEntityReference != null)`
- **ctor** `if(this.minMoveDistanceRecomputeSquared > 0.0D && this.targetDeltaSquared > this.minMoveDistanceRecomputeSquared)`
- **ctor** `if(this.cosHalfRecomputeConeAngle < 1.0F)`
- **ctor** `if(this.dbgStatus)`
- **ctor** `if(this.dbgStatus)`
- **ctor** `if(this.throttleCount > this.throttleIgnoreCount)`
- **ctor** `if(this.minMoveDistanceRecomputeSquared > 0.0D && this.targetDeltaSquared > this.minMoveDistanceRecomputeSquared)`
- **ctor** `if(this.dbgMotionState)`
- **ctor** `if(this.cosHalfRecomputeConeAngle < 1.0F)`
- **ctor** `initComputePath(ref, position, this.lastPathedPosition, this, activeMotionController, this.probeMoveData, this.sharedNodePoolProvider, componentAccessor)`
- **ctor** `isAdjustRangeByHitboxSize(support)`
- **method** `boolean isGoalReached(Ref<EntityStore> ref, MotionController activeMotionController, Vector3d position, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean isGoalReached(Ref<EntityStore> paramRef, MotionController paramMotionController, Vector3d paramVector3d1, Vector3d paramVector3d2, ComponentAccessor<EntityStore> paramComponentAccessor)`  
  _abstract_
- **ctor** `log("Recomputing Path - Target moved")`
- **ctor** `log("Recomputing Path - Target left 2D cone")`
- **ctor** `log("Recomputing Path - Target left cone")`
- **ctor** `log("MotionFindWithTarget: Aborting throttling - Target moved")`
- **ctor** `log("MotionFindWithTarget: Reprojecting %s -> %s", this.self, this.other)`
- **method** `boolean mustAbortThrottling(MotionController motionController, Ref<EntityStore> ref)`  
  _protected_
- **method** `boolean mustRecomputePath(@Nonnull MotionController activeMotionController)`  
  _public_
- **method** `void onBlockedPath()`  
  _public_
- **ctor** `onBlockedPath()`
- **method** `void onNoPathFound(MotionController motionController)`  
  _public_
- **ctor** `onNoPathFound(motionController)`
- **method** `void onSteering(MotionController activeMotionController, @Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `resetThrottleCount()`
- **method** `boolean shouldDeferPathComputation(@Nonnull MotionController motionController, Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `AStarBase.Progress startComputePath(@Nonnull Ref<EntityStore> ref, Role role, @Nonnull MotionController activeMotionController, @Nonnull Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `subtract(position)`
- **ctor** `translateToAccessiblePosition(this.lastAccessibleTargetPosition, this.targetBoundingBox, 0.0D, 320.0D, componentAccessor)`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`

