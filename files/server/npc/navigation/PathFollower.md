# server/npc/navigation/PathFollower.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/navigation/PathFollower.java`

## Types

### class `PathFollower`

```java
public class PathFollower
```

#### Fields

- `double blendHeading`  
  _protected_
- `IWaypoint currentWaypoint`  
  _protected_
- `double currentWaypointDistanceSquared`  
  _protected_
- `boolean debugNodes`  
  _protected_
- `Vector3d direction`  
  _final_
- `double distanceSquared`
- `double dotDD`
- `double dotDP`
- `return false`
- `return false`
- `return false`
- `return false`
- `FrozenWaypoint frozenWaypoint`  
  _protected_
- `int i`
- `boolean isWaypointFrozen`  
  _protected_
- `int l`
- `Vector3d lastWaypointPosition`  
  _final_
- `Target len`
- `Target len`
- `double length`
- `int length`
- `IWaypoint middleNode`
- `int middleSkip`
- `IWaypoint nextWaypoint`
- `IWaypoint node`
- `return null`
- `return null`
- `int pathSmoothing`  
  _protected_
- `Vector3d position`  
  _final_
- `Vector3d projection`  
  _final_
- `double projectionLength`
- `boolean reachedWaypoint`
- `Vector3d rejection`  
  _final_
- `double rejectionWeight`  
  _protected_
- `double relativeSpeed`  
  _protected_
- `double relativeSpeedWaypoint`  
  _protected_
- `boolean shouldSmoothPath`  
  _protected_
- `int skip`
- `int startLength`
- `IWaypoint startNode`
- `Vector3d target`
- `Vector3d tempPath`  
  _final_
- `Vector3d tempVector`  
  _final_
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `IWaypoint waypoint`
- `Vector3d waypointPosition`
- `double waypointRadius`  
  _protected_
- `double waypointRadiusSquared`  
  _protected_
- `float yaw`

#### Methods / Constructors

- **ctor** `advance(skip)`
- **ctor** `advance(middleSkip)`
- **method** `IWaypoint advance(int skip)`  
  _public_
- **ctor** `assign(startPosition)`
- **ctor** `assign(this.tempVector)`
- **ctor** `assign(this.tempVector)`
- **ctor** `assign(waypointPosition)`
- **method** `boolean canMoveTo(@Nonnull Ref<EntityStore> ref, @Nonnull MotionController motionController, @Nonnull Vector3d position, @Nonnull Vector3d targetPosition, @Nonnull ProbeMoveData probeMoveData, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `canMoveTo(ref, motionController, 9.999999994736442E-8D, 0.5D, componentAccessor)`
- **method** `void clearPath()`  
  _public_
- **ctor** `computeRejection(currentPosition, target, activeMotionController)`
- **method** `void computeRejection(@Nonnull Vector3d currentPosition, @Nonnull Vector3d target, @Nonnull MotionController activeMotionController)`  
  _public_
- **ctor** `dot(this.tempVector)`
- **ctor** `enableHeadingBlending()`
- **ctor** `enableHeadingBlending(yaw, waypointPosition, this.blendHeading)`
- **method** `void executePath(@Nonnull Vector3d currentPosition, @Nonnull MotionController activeMotionController, @Nonnull Steering desiredSteering)`  
  _public_
- **ctor** `freezeWaypoint()`
- **method** `boolean freezeWaypoint()`  
  _public_
- **method** `new FrozenWaypoint()`
- **method** `IWaypoint getCurrentWaypoint()`  
  _public_
- **method** `Vector3d getCurrentWaypointPosition()`  
  _public_
- **ctor** `getCurrentWaypointPosition()`
- **ctor** `getLength()`
- **ctor** `getLength()`
- **ctor** `getLength()`
- **method** `int getLength()`  
  _public_
- **method** `IWaypoint getNextWaypoint()`  
  _public_
- **ctor** `getNextWaypoint()`
- **ctor** `getNextWaypoint()`
- **method** `Vector3d getNextWaypointPosition()`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **method** `Vector3d getPosition()`  
  _public_
- **method** `double getRelativeSpeed()`  
  _public_
- **ctor** `headingFromDirection(this.tempVector.x, this.tempVector.z)`
- **ctor** `if(this.currentWaypoint == null)`
- **ctor** `if(length > this.waypointRadius)`
- **ctor** `if(this.debugNodes)`
- **ctor** `if(reachedWaypoint)`
- **ctor** `if(this.currentWaypoint == null)`
- **ctor** `if(this.blendHeading > 0.0D)`
- **ctor** `if(length == 1)`
- **ctor** `if(this.debugNodes)`
- **method** `boolean isWaypointFrozen()`  
  _public_
- **ctor** `length()`
- **ctor** `min(this.pathSmoothing, length - 1)`
- **ctor** `next()`
- **ctor** `next()`
- **method** `IWaypoint next()`  
  _public_
- **method** `boolean pathInFinalStage()`  
  _public_
- **ctor** `requirePreciseMovement(waypointPosition)`
- **ctor** `scale(dotDP / dotDD)`
- **ctor** `scale(this.rejectionWeight)`
- **method** `void setBlendHeading(double blendHeading)`  
  _public_
- **method** `void setDebugNodes(boolean debugNodes)`  
  _public_
- **ctor** `setMaxDistance(length)`
- **method** `void setPath(IWaypoint firstWaypoint, @Nonnull Vector3d startPosition)`  
  _public_
- **method** `void setPathSmoothing(int pathSmoothing)`  
  _public_
- **method** `void setRejectionWeight(double rejectionWeight)`  
  _public_
- **method** `void setRelativeSpeed(double relativeSpeed)`  
  _public_
- **method** `void setRelativeSpeedWaypoint(double relativeSpeedWaypoint)`  
  _public_
- **ctor** `setTargetPosition(targetPosition)`
- **method** `void setWaypointFrozen(boolean waypointFrozen)`  
  _public_
- **method** `void setWaypointRadius(double waypointRadius)`  
  _public_
- **method** `boolean shouldSmoothPath()`  
  _public_
- **method** `void smoothPath(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d position, @Nonnull MotionController motionController, @Nonnull ProbeMoveData probeMoveData, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `squaredLength()`
- **ctor** `subtract(currentPosition)`
- **ctor** `subtract(this.rejection)`
- **ctor** `subtract(waypointPosition)`
- **method** `boolean updateCurrentTarget(@Nonnull Vector3d entityPosition, @Nonnull MotionController motionController)`  
  _public_
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **ctor** `waypointDistanceSquared(waypointPosition, entityPosition)`
- **ctor** `waypointDistanceSquared(waypointPosition, entityPosition)`
- **ctor** `while(skip > 1)`

### class `FrozenWaypoint`

```java
static class FrozenWaypoint implements IWaypoint
```

#### Fields

- `return null`
- `return null`
- `Vector3d position`  
  _final_

#### Methods / Constructors

- **method** `IWaypoint advance(int skip)`  
  _public_
- **method** `int getLength()`  
  _public_
- **method** `Vector3d getPosition()`  
  _public_
- **method** `IWaypoint next()`  
  _public_
- **method** `new Vector3d()`

