# server/npc/corecomponents/entity/HeadMotionWatch.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/HeadMotionWatch.java`

## Types

### class `HeadMotionWatch`

```java
public class HeadMotionWatch extends HeadMotionBase
```

#### Fields

- `Model model`
- `ModelComponent> MODEL_COMPONENT_TYPE`
- `ModelComponent modelComponent`
- `float pitch`
- `Vector3d position`
- `IPositionProvider positionProvider`
- `double relativeTurnSpeed`  
  _final_
- `ModelComponent targetModelComponent`
- `Ref<EntityStore> targetRef`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `double x`
- `double y`
- `float yaw`
- `double z`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clearTranslation()`
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Steering desiredSteering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getComponent(targetRef, MODEL_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, MODEL_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getEyeHeight()`
- **ctor** `getModel()`
- **ctor** `getPosition()`
- **ctor** `getPositionProvider()`
- **ctor** `getRelativeTurnSpeed(support)`
- **ctor** `getTarget()`
- **ctor** `getX()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **ctor** `getZ()`
- **method** `public HeadMotionWatch(@Nonnull BuilderHeadMotionWatch builderHeadMotionWatch, @Nonnull BuilderSupport support)`
- **ctor** `if(targetRef != null)`
- **ctor** `pitchFromDirection(x, y, z)`
- **ctor** `setPitch(pitch)`
- **ctor** `setRelativeTurnSpeed(this.relativeTurnSpeed)`
- **ctor** `setYaw(yaw)`

