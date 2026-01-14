# server/npc/corecomponents/movement/BodyMotionTakeOff.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/movement/BodyMotionTakeOff.java`

## Types

### class `BodyMotionTakeOff`

```java
public class BodyMotionTakeOff extends BodyMotionBase
```

#### Fields

- `return false`
- `double jumpSpeed`  
  _final_
- `NPCEntity npcComponent`
- `Vector3d position`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `public BodyMotionTakeOff(@Nonnull BuilderBodyMotionTakeOff builderBodyMotionTakeOff)`
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Steering desiredSteering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getJumpSpeed()`
- **ctor** `getPosition()`
- **ctor** `setActiveMotionController(ref, npcComponent, "Fly", componentAccessor)`
- **ctor** `takeOff(ref, this.jumpSpeed, componentAccessor)`

