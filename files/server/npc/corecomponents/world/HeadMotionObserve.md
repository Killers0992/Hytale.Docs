# server/npc/corecomponents/world/HeadMotionObserve.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/HeadMotionObserve.java`

## Types

### class `HeadMotionObserve`

```java
public class HeadMotionObserve extends HeadMotionBase
```

#### Fields

- `float[] angleRange`  
  _final_
- `int currentViewSegment`  
  _protected_
- `double delay`  
  _protected_
- `return false`
- `return false`
- `float fullSector`
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `CameraSettings headRotationRestrictions`
- `boolean invertedDirection`  
  _protected_
- `float max`
- `float min`
- `ModelComponent modelComponent`
- `double[] pauseTimeRange`  
  _final_
- `boolean pickRandomAngle`  
  _final_
- `double preDelay`  
  _protected_
- `double relativeTurnSpeed`  
  _final_
- `float segment`
- `SteeringForceRotate steeringForceRotate`  
  _final_
- `float targetBodyOffsetYaw`  
  _protected_
- `int thisSegment`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `int viewSegments`  
  _final_
- `Rangef yawRange`

#### Methods / Constructors

- **method** `void activate(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Steering desiredSteering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getAngleRange(support)`
- **ctor** `getAngleRange()`
- **ctor** `getCamera()`
- **ctor** `getPauseTimeRange(support)`
- **ctor** `getRelativeTurnSpeed(support)`
- **ctor** `getRotation()`
- **ctor** `getViewSegments(support)`
- **method** `public HeadMotionObserve(@Nonnull BuilderHeadMotionObserve builder, @Nonnull BuilderSupport support)`
- **ctor** `if(this.preDelay > 0.0D)`
- **ctor** `if(this.delay > 0.0D)`
- **ctor** `if(this.pickRandomAngle)`
- **method** `else if(this.viewSegments > 1)`
- **method** `else if(!this.invertedDirection)`
- **ctor** `isPickRandomAngle(support)`
- **ctor** `max(this.angleRange[0], limitMin)`
- **ctor** `min(this.angleRange[1], limitMax)`
- **ctor** `pickNextAngle(ref, componentAccessor)`
- **ctor** `pickNextAngle(ref, componentAccessor)`
- **method** `void pickNextAngle(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `randomRange(this.pauseTimeRange)`
- **ctor** `randomRange(min, max)`
- **ctor** `randomRange(this.pauseTimeRange)`
- **ctor** `setRelativeTurnSpeed(this.relativeTurnSpeed)`
- **method** `new SteeringForceRotate()`
- **method** `boolean tickDelay(double dt)`  
  _protected_
- **method** `boolean tickPreDelay(double dt)`  
  _protected_
- **ctor** `wrapAngle(max - min)`

