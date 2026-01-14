# server/npc/corecomponents/combat/BodyMotionAimCharge.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/combat/BodyMotionAimCharge.java`

## Types

### class `BodyMotionAimCharge`

```java
public class BodyMotionAimCharge extends BodyMotionBase
```

#### Fields

- `AimingData aimingData`  
  _final_
- `Vector3f bodyRotation`
- `Vector3d direction`  
  _final_
- `double distance`
- `double distanceToTarget`
- `float pitch`
- `ProbeMoveData probeMoveData`  
  _final_
- `double relativeTurnSpeed`  
  _final_
- `Vector3d selfPosition`
- `Ref<EntityStore> target`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `double x`
- `double y`
- `float yaw`
- `double z`

#### Methods / Constructors

- **method** `new AimingData()`
- **method** `public BodyMotionAimCharge(@Nonnull BuilderBodyMotionAimCharge builder, @Nonnull BuilderSupport support)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clearSolution()`
- **ctor** `clearSolution()`
- **ctor** `clearSolution()`
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Steering desiredSteering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getPosition()`
- **ctor** `getRelativeTurnSpeed(support)`
- **ctor** `getRotation()`
- **ctor** `getTarget()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **ctor** `if(distance < distanceToTarget - 1.0E-6D)`
- **ctor** `pitchFromDirection(x, y, z)`
- **method** `void preComputeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `probeMove(ref, selfPosition, this.direction, this.probeMoveData, componentAccessor)`
- **method** `new ProbeMoveData()`
- **ctor** `setHaveAttacked(false)`
- **ctor** `setOrientation(yaw, pitch)`
- **ctor** `setPitch(pitch)`
- **ctor** `setRelativeTurnSpeed(this.relativeTurnSpeed)`
- **ctor** `setTarget(target)`
- **ctor** `setYaw(yaw)`
- **ctor** `subtract(selfPosition)`
- **method** `new Vector3d()`
- **ctor** `waypointDistance(selfPosition, this.direction)`

