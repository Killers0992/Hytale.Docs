# server/npc/corecomponents/movement/BodyMotionMaintainDistance.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/movement/BodyMotionMaintainDistance.java`

## Types

### class `BodyMotionMaintainDistance`

```java
public class BodyMotionMaintainDistance extends BodyMotionBase
```

#### Fields

- `MotionController activeMotionController`
- `MotionController activeMotionController`
- `float angle`
- `boolean approaching`  
  _protected_
- `double before`
- `double before`
- `DoubleParameterProvider cachedMaxRangeProvider`  
  _protected_
- `DoubleParameterProvider cachedMinRangeProvider`  
  _protected_
- `DoubleParameterProvider cachedPositioningAngleProvider`  
  _protected_
- `double[] desiredDistanceRange`  
  _final_
- `float difference`
- `double distanceSquared`
- `return false`
- `return false`
- `return false`
- `return false`
- `SteeringForceEvade flee`  
  _final_
- `boolean forceNewTargetRange`
- `double[] initialDesiredDistanceRange`  
  _final_
- `boolean initialised`  
  _protected_
- `double max`
- `double max`
- `d max`
- `int maxRangeProviderSlot`  
  _final_
- `double min`
- `double min`
- `int minRangeProviderSlot`  
  _final_
- `MotionController motionController`
- `double moveThreshold`  
  _final_
- `double moveTowardsSlowdownThreshold`  
  _final_
- `boolean movingAway`  
  _protected_
- `double newX`
- `double newZ`
- `NPCEntity npcComponent`
- `ParameterProvider parameterProvider`
- `boolean pauseStrafing`  
  _protected_
- `float POSITIONING_ANGLE_THRESHOLD`  
  _final_
- `double positioningAngle`
- `int positioningAngleProviderSlot`  
  _final_
- `IPositionProvider positionProvider`
- `boolean recalculateMinThreshold`
- `double relativeBackwardsSpeed`  
  _final_
- `double relativeForwardsSpeed`  
  _final_
- `SteeringForcePursue seek`  
  _final_
- `Vector3d selfPosition`
- `float selfYaw`
- `double strafingDelay`  
  _protected_
- `int strafingDirection`  
  _protected_
- `double[] strafingDurationRange`  
  _final_
- `double[] strafingFrequencyRange`  
  _final_
- `double targetDistance`
- `double targetDistance`
- `double targetDistance`
- `double targetDistanceFactor`  
  _final_
- `double targetDistanceSquared`  
  _protected_
- `Vector3d targetPosition`  
  _final_
- `Ref<EntityStore> targetRef`
- `TransformComponent targetTransformComponent`
- `float targetYaw`
- `double[] thresholdDistanceRangeSquared`  
  _final_
- `Vector3d toTarget`  
  _final_
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `Vector3d translation`
- `return true`
- `double value`
- `double value`
- `double x`
- `double z`

#### Methods / Constructors

- **method** `public BodyMotionMaintainDistance(@Nonnull BuilderBodyMotionMaintainDistance builder, @Nonnull BuilderSupport support)`
- **ctor** `clear()`
- **ctor** `compute(desiredSteering)`
- **ctor** `compute(desiredSteering)`
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role support, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Steering desiredSteering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void deactivate(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `deactivate(ref, role, componentAccessor)`
- **ctor** `distanceSquaredTo(this.targetPosition)`
- **ctor** `getActiveMotionController()`
- **ctor** `getActiveMotionController()`
- **ctor** `getActiveMotionController()`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getDesiredDistanceRange(support)`
- **ctor** `getDoubleParameter()`
- **ctor** `getDoubleParameter()`
- **ctor** `getDoubleParameter()`
- **ctor** `getDoubleParameter()`
- **ctor** `getDoubleParameter()`
- **ctor** `getMoveThreshold(support)`
- **ctor** `getMoveTowardsSlowdownThreshold(support)`
- **ctor** `getParameterProvider(this.minRangeProviderSlot)`
- **ctor** `getParameterProvider(this.maxRangeProviderSlot)`
- **ctor** `getParameterProvider(this.positioningAngleProviderSlot)`
- **ctor** `getParameterSlot("MinRange")`
- **ctor** `getParameterSlot("MaxRange")`
- **ctor** `getParameterSlot("PositioningAngle")`
- **ctor** `getPosition()`
- **ctor** `getPositionProvider()`
- **ctor** `getRelativeBackwardsSpeed(support)`
- **ctor** `getRelativeForwardsSpeed(support)`
- **ctor** `getStrafingDurationRange(support)`
- **ctor** `getStrafingFrequencyRange(support)`
- **ctor** `getTarget()`
- **ctor** `getTargetDistanceFactor(support)`
- **ctor** `getTranslation()`
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `if(!this.initialised)`
- **ctor** `if(sensorInfo != null)`
- **ctor** `if(parameterProvider instanceof DoubleParameterProvider)`
- **ctor** `if(parameterProvider instanceof DoubleParameterProvider)`
- **ctor** `if(parameterProvider instanceof DoubleParameterProvider)`
- **ctor** `if(this.cachedMinRangeProvider != null)`
- **ctor** `if(value != -1.7976931348623157E308D)`
- **ctor** `if(before != this.desiredDistanceRange[0])`
- **ctor** `if(this.cachedMaxRangeProvider != null)`
- **ctor** `if(value != -1.7976931348623157E308D)`
- **ctor** `if(before != this.desiredDistanceRange[1])`
- **ctor** `if(this.cachedPositioningAngleProvider != null)`
- **ctor** `if(this.desiredDistanceRange[0] > this.desiredDistanceRange[1])`
- **ctor** `if(recalculateMinThreshold)`
- **ctor** `if(forceNewTargetRange)`
- **ctor** `if(distanceSquared > this.thresholdDistanceRangeSquared[1])`
- **ctor** `if(!this.approaching)`
- **ctor** `if(!this.movingAway)`
- **method** `else if(this.approaching || this.movingAway)`
- **ctor** `if(this.strafingDurationRange[1] > 0.0D || positioningAngle != Double.MAX_VALUE)`
- **ctor** `if(positioningAngle == Double.MAX_VALUE)`
- **ctor** `if(this.pauseStrafing)`
- **ctor** `if(targetRef != null)`
- **ctor** `if(!this.pauseStrafing)`
- **ctor** `if(this.strafingDelay > 0.0D)`
- **ctor** `lerp(this.desiredDistanceRange[0], this.desiredDistanceRange[1], 1.0D - this.targetDistanceFactor)`
- **ctor** `lerp(this.desiredDistanceRange[0], this.desiredDistanceRange[1], this.targetDistanceFactor)`
- **ctor** `lerp(this.desiredDistanceRange[0], this.desiredDistanceRange[1], 1.0D - this.targetDistanceFactor)`
- **ctor** `lerp(this.desiredDistanceRange[0], this.desiredDistanceRange[1], this.targetDistanceFactor)`
- **ctor** `max(0.0D, this.initialDesiredDistanceRange[0] - this.moveThreshold)`
- **ctor** `max(0.0D, this.desiredDistanceRange[0] - this.moveThreshold)`
- **ctor** `normalize()`
- **ctor** `providePosition(this.targetPosition)`
- **ctor** `randomRange(this.strafingDurationRange)`
- **ctor** `randomRange(this.strafingFrequencyRange)`
- **ctor** `requireDepthProbing()`
- **ctor** `rotateY(angle)`
- **ctor** `scaleTranslation(this.relativeForwardsSpeed)`
- **ctor** `scaleTranslation(this.relativeBackwardsSpeed)`
- **ctor** `scaleTranslation(this.relativeForwardsSpeed)`
- **ctor** `setBackingAway(false)`
- **ctor** `setBackingAway(false)`
- **ctor** `setBackingAway(true)`
- **ctor** `setBackingAway(true)`
- **ctor** `setBackingAway(false)`
- **ctor** `setDistances(targetDistance + this.moveTowardsSlowdownThreshold, targetDistance)`
- **ctor** `setPositions(selfPosition, this.targetPosition)`
- **ctor** `setPositions(selfPosition, this.targetPosition)`
- **ctor** `setTranslation(this.toTarget)`
- **ctor** `setX(newX)`
- **ctor** `setY(0.0D)`
- **ctor** `setYaw(targetYaw)`
- **ctor** `setZ(newZ)`
- **method** `new SteeringForceEvade()`
- **method** `new SteeringForcePursue()`
- **method** `boolean tickStrafingDelay(double dt)`  
  _protected_
- **method** `new Vector3d()`
- **method** `new Vector3d()`

