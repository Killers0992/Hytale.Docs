# server/npc/corecomponents/combat/HeadMotionAim.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/combat/HeadMotionAim.java`

## Types

### class `HeadMotionAim`

```java
public class HeadMotionAim extends HeadMotionBase
```

#### Fields

- `AimingData aimingData`  
  _final_
- `BallisticData ballisticData`
- `BoundingBox> BOUNDING_BOX_COMPONENT_TYPE`
- `Box boundingBox`
- `BoundingBox boundingBoxComponent`
- `boolean deflection`  
  _final_
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `double hitProbability`  
  _final_
- `Ref<EntityStore> lastTargetReference`  
  _protected_
- `double maxY`
- `double minY`
- `ModelComponent> MODEL_COMPONENT_TYPE`
- `ModelComponent modelComponent`
- `Vector3d position`
- `IPositionProvider positionProvider`
- `ThreadLocalRandom random`
- `double relativeTurnSpeed`  
  _final_
- `double spread`  
  _final_
- `double spread2`
- `double spreadX`  
  _protected_
- `double spreadY`  
  _protected_
- `double spreadZ`  
  _protected_
- `Vector3d steeringVelocity`
- `Ref<EntityStore> targetRef`
- `Velocity targetVelocityComponent`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `double vx`
- `double vy`
- `double vz`
- `double x`
- `double xxyyzz`
- `double xxzz`
- `double y`
- `double z`

#### Methods / Constructors

- **method** `void activate(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `new AimingData()`
- **ctor** `clear()`
- **ctor** `clearTranslation()`
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role support, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Steering desiredSteering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `current()`
- **ctor** `getBallisticData()`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, MODEL_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, BOUNDING_BOX_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getEyeHeight()`
- **ctor** `getHitProbability()`
- **ctor** `getPitch()`
- **ctor** `getPitch()`
- **ctor** `getPosition()`
- **ctor** `getPositionProvider()`
- **ctor** `getRelativeTurnSpeed(support)`
- **ctor** `getRotation()`
- **ctor** `getSpread()`
- **ctor** `getTarget()`
- **ctor** `getVelocity()`
- **ctor** `getVerticalCenterShot()`
- **ctor** `getX()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getYaw()`
- **ctor** `getYaw()`
- **ctor** `getZ()`
- **ctor** `getZ()`
- **method** `public HeadMotionAim(@Nonnull BuilderHeadMotionAim builder, @Nonnull BuilderSupport support)`
- **ctor** `if(targetRef != null)`
- **ctor** `if(boundingBox != null)`
- **ctor** `if(this.deflection)`
- **method** `else if(boundingBox != null)`
- **ctor** `if(minY > 0.0D)`
- **method** `else if(maxY < 0.0D)`
- **ctor** `if(ballisticData != null)`
- **ctor** `isDeflection()`
- **method** `void preComputeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `setDepthOffset(0.0D, false)`
- **ctor** `setHaveAttacked(true)`
- **ctor** `setHaveAttacked(true)`
- **ctor** `setHaveAttacked(false)`
- **ctor** `setOrientation(yaw, pitch)`
- **ctor** `setPitch(pitch)`
- **ctor** `setRelativeTurnSpeed(this.relativeTurnSpeed)`
- **ctor** `setTarget(targetRef)`
- **ctor** `setTarget(null)`
- **ctor** `setYaw(yaw)`

