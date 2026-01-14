# server/npc/corecomponents/debug/BodyMotionTestProbe.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/debug/BodyMotionTestProbe.java`

## Types

### class `BodyMotionTestProbe`

```java
public class BodyMotionTestProbe extends BodyMotionBase /* */
```

#### Fields

- `double adjustDistance`  
  _final_
- `double adjustX`  
  _final_
- `double adjustZ`  
  _final_
- `Vector3d direction`  
  _final_
- `boolean displayText`  
  _protected_
- `double distance`
- `return false`
- `return false`
- `double length`
- `NPCEntity npcComponent`
- `float pitch`
- `Vector3d position`
- `Vector3d position`
- `ProbeMoveData probeMoveData`  
  _final_
- `float snapAngle`  
  _final_
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `return true`
- `double x`
- `double x`
- `double y`
- `float yaw`
- `double z`
- `double z`

#### Methods / Constructors

- **method** `void activate(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `public BodyMotionTestProbe(@Nonnull BuilderBodyMotionTestProbe builderBodyMotionTestProbe)`
- **ctor** `clear()`
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Steering desiredSteering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getAdjustDistance()`
- **ctor** `getAdjustX()`
- **ctor** `getAdjustZ()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **ctor** `if(this.adjustDistance > 0.0D)`
- **ctor** `if(this.snapAngle > 0.0F && this.snapAngle < 3.1415927F)`
- **ctor** `isDebugFlagSet(RoleDebugFlags.DisplayCustom)`
- **ctor** `length()`
- **ctor** `moveTo(ref, x, position.y, z, componentAccessor)`
- **ctor** `pitchFromDirection(x, y, z)`
- **ctor** `probeMove(ref, position, this.direction, this.probeMoveData, componentAccessor)`
- **method** `new ProbeMoveData()`
- **ctor** `setLength(this.adjustDistance)`
- **ctor** `setLength(length)`
- **ctor** `setPitch(pitch)`
- **ctor** `setSaveSegments(true)`
- **ctor** `setYaw(yaw)`
- **ctor** `subtract(position)`
- **method** `new Vector3d()`

