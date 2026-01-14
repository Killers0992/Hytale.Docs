# server/npc/corecomponents/movement/SensorNav.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/movement/SensorNav.java`

## Types

### class `SensorNav`

```java
public class SensorNav extends SensorBase
```

#### Fields

- `return false`
- `MotionController motionController`
- `EnumSet<NavState> navStates`  
  _final_
- `return null`
- `double targetDelta`
- `double targetDeltaSquared`  
  _final_
- `double throttleDuration`  
  _final_

#### Methods / Constructors

- **ctor** `getActiveMotionController()`
- **ctor** `getNavStates(builderSupport)`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getTargetDelta(builderSupport)`
- **ctor** `getThrottleDuration(builderSupport)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public SensorNav(@Nonnull BuilderSensorNav builderSensorNav, @Nonnull BuilderSupport builderSupport)`

