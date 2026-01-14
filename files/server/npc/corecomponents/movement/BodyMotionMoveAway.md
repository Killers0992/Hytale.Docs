# server/npc/corecomponents/movement/BodyMotionMoveAway.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/movement/BodyMotionMoveAway.java`

## Types

### class `BodyMotionMoveAway`

```java
public class BodyMotionMoveAway extends BodyMotionFindWithTarget /* */
```

#### Fields

- `Vector3f bodyRotation`
- `float changeDirectionViewSector`  
  _final_
- `double desiredAltitudeWeight`
- `double erraticChangeDurationMultiplier`  
  _final_
- `double erraticDistance`
- `double erraticDistanceSquared`  
  _final_
- `float erraticExtraJitter`
- `float erraticJitter`  
  _final_
- `SteeringForceEvade evade`  
  _final_
- `float fleeDirection`  
  _protected_
- `double[] holdDirectionDurationRange`  
  _final_
- `double holdDirectionTimeRemaining`  
  _protected_
- `boolean inErraticRange`
- `float jitter`
- `float jitterAngle`  
  _final_
- `Vector3d lastTargetPosition`
- `MotionController motionController`
- `NPCEntity npcComponent`
- `Vector3d selfPosition`
- `float speedMultiplier`
- `double stopDistance`  
  _final_
- `double stopDistanceSquared`  
  _final_
- `TransformComponent transformComponent`
- `return true`

#### Methods / Constructors

- **method** `void activate(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `activate(ref, role, componentAccessor)`
- **method** `public BodyMotionMoveAway(@Nonnull BuilderBodyMotionMoveAway builderMotionFind, @Nonnull BuilderSupport support)`
- **ctor** `clamp(this.jitterAngle + erraticExtraJitter, 0.0F, 3.1415927F)`
- **ctor** `clear()`
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider infoProvider, double dt, @Nonnull Steering desiredSteering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `computeSteering(ref, role, infoProvider, dt, desiredSteering, componentAccessor)`
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, Vector3d position, @Nonnull Steering desiredSteering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `float estimateToGoal(@Nonnull AStarBase aStarBase, Vector3d fromPosition, @Nonnull MotionController motionController)`  
  _public_
- **method** `void findBestPath(@Nonnull AStarBase aStarBase, MotionController controller)`  
  _public_
- **ctor** `getActiveMotionController()`
- **ctor** `getChangeDirectionViewSectorRadians(support)`
- **ctor** `getCurrentHorizontalSpeedMultiplier(ref, componentAccessor)`
- **ctor** `getDesiredAltitudeWeight()`
- **ctor** `getDirectionJitterRadians(support)`
- **ctor** `getErraticChangeDurationMultiplier(support)`
- **ctor** `getErraticDistance(support)`
- **ctor** `getErraticExtraJitterRadians(support)`
- **ctor** `getHoldDirectionDurationRange(support)`
- **ctor** `getLastTargetPosition()`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `getStopDistance(support)`
- **ctor** `if(speedMultiplier == 0.0F)`
- **ctor** `if(this.holdDirectionTimeRemaining <= 0.0D)`
- **method** `boolean isGoalReached(Ref<EntityStore> ref, AStarBase aStarBase, @Nonnull AStarNode aStarNode, MotionController motionController, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean isGoalReached(Ref<EntityStore> ref, @Nonnull MotionController motionController, Vector3d position, Vector3d lastTestedPosition, ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `randomRange(-jitter, jitter)`
- **ctor** `randomRange(this.holdDirectionDurationRange)`
- **ctor** `setAdhereToDirectionHint(true)`
- **ctor** `setDirectionHint(this.fleeDirection)`
- **ctor** `setPositions(selfPosition, lastTargetPosition)`
- **method** `new SteeringForceEvade()`

