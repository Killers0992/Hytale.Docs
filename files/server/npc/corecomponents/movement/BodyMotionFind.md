# server/npc/corecomponents/movement/BodyMotionFind.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/movement/BodyMotionFind.java`

## Types

### class `BodyMotionFind`

```java
public class BodyMotionFind extends BodyMotionFindWithTarget /* */
```

#### Fields

- `double abortDistance`  
  _final_
- `double abortDistanceSquared`  
  _final_
- `AStarWithTarget aStarWithTarget`
- `Vector3f bodyRotation`
- `double desiredAltitudeWeight`
- `double differenceY`
- `Vector3d direction`
- `double distance`  
  _final_
- `double distanceSquared`  
  _final_
- `double effectiveDistance`
- `double effectiveDistanceSquared`  
  _protected_
- `return false`
- `return false`
- `return false`
- `return false`
- `double[] heightDifference`
- `double heightDifferenceMax`  
  _final_
- `double heightDifferenceMin`  
  _final_
- `MotionController motionController`
- `Vector3d position`
- `Vector3d position`
- `boolean reachable`  
  _final_
- `SteeringForcePursue seek`  
  _final_
- `double switchToSteeringDistance`  
  _final_
- `double switchToSteeringDistanceSquared`  
  _final_
- `Vector3d targetPosition`
- `Vector3d tempDirectionVector`  
  _final_
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `return true`

#### Methods / Constructors

- **method** `public BodyMotionFind(@Nonnull BuilderBodyMotionFind builderMotionFind, @Nonnull BuilderSupport support)`
- **method** `boolean canComputeMotion(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider infoProvider, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean canReachTarget(@Nonnull Ref<EntityStore> ref, @Nonnull MotionController motionController, @Nonnull Vector3d position, @Nonnull Vector3d targetPosition, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `boolean canSwitchToSteering(@Nonnull Ref<EntityStore> ref, @Nonnull MotionController motionController, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull Vector3d position, @Nonnull Steering desiredSteering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `return containsPosition(position, endPosition)`
- **method** `boolean containsPosition(@Nonnull Vector3d position, @Nonnull Vector3d endPosition)`  
  _protected_
- **method** `boolean containsPosition(double p, double min, double max, double v)`  
  _static_
- **ctor** `distanceTo(fromPosition)`
- **method** `float estimateToGoal(@Nonnull AStarBase aStarBase, @Nonnull Vector3d fromPosition, MotionController motionController)`  
  _public_
- **method** `void findBestPath(@Nonnull AStarBase aStarBase, MotionController controller)`  
  _public_
- **ctor** `getAbortDistance(support)`
- **ctor** `getActiveMotionController()`
- **ctor** `getDesiredAltitudeWeight()`
- **ctor** `getHeightDifference(support)`
- **ctor** `getLastAccessibleTargetPosition(activeMotionController, true, componentAccessor)`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getReachable(support)`
- **ctor** `getRotation()`
- **ctor** `getStopDistance(support)`
- **ctor** `getSwitchToSteeringDistance(support)`
- **ctor** `if(this.dbgMotionState)`
- **ctor** `if(this.selfBoundingBox != null && this.adjustRangeByHitboxSize)`
- **ctor** `if(this.targetBoundingBox != null)`
- **method** `return isBoundingBoxesOverlapping(this.probeMoveData.probePosition, targetPosition)`
- **method** `boolean isBoundingBoxesOverlapping(@Nonnull Vector3d position, @Nonnull Vector3d endPosition)`  
  _protected_
- **ctor** `isGoalReached(ref, activeMotionController, this.probeMoveData.probePosition, targetPosition, componentAccessor)`
- **method** `boolean isGoalReached(@Nonnull Ref<EntityStore> ref, @Nonnull MotionController motionController, @Nonnull Vector3d position, @Nonnull Vector3d targetPosition, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `boolean isGoalReached(@Nonnull Ref<EntityStore> ref, AStarBase aStarBase, @Nonnull AStarNode aStarNode, @Nonnull MotionController motionController, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `log("MotionFind: computing canSwitchToSteering")`
- **ctor** `lookAtTarget(ref, steering, componentAccessor)`
- **ctor** `lookAtTarget(ref, steering, componentAccessor)`
- **method** `void lookAtTarget(@Nonnull Ref<EntityStore> ref, @Nonnull Steering steering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `void onDeferring(MotionController motionController, @Nonnull Ref<EntityStore> ref, @Nonnull Steering steering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `onDeferring(motionController, ref, steering, componentAccessor)`
- **method** `void onThrottling(MotionController motionController, @Nonnull Ref<EntityStore> ref, @Nonnull Steering steering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `onThrottling(motionController, ref, steering, componentAccessor)`
- **ctor** `probeMove(ref, this.probeMoveData, componentAccessor)`
- **ctor** `probeMove(ref, position, direction, this.probeMoveData, componentAccessor)`
- **ctor** `return(this.selfBoundingBox != null)`
- **ctor** `return(v >= min && v < max)`
- **ctor** `setTargetPosition(targetPosition)`
- **method** `boolean shouldSkipSteering(@Nonnull Ref<EntityStore> ref, @Nonnull MotionController activeMotionController, @Nonnull Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `new SteeringForcePursue()`
- **ctor** `subtract(position)`
- **ctor** `subtract(position)`
- **method** `new Vector3d()`

