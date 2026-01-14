# server/npc/corecomponents/interaction/SensorCanInteract.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/interaction/SensorCanInteract.java`

## Types

### class `SensorCanInteract`

```java
public class SensorCanInteract extends SensorBase
```

#### Fields

- `Attitude attitude`
- `EnumSet<Attitude> attitudes`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `HeadRotation headRotationComponent`
- `float headRotationYaw`
- `return null`
- `Vector3d position`
- `Archetype<EntityStore> targetArchetype`
- `Vector3d targetPosition`
- `Ref<EntityStore> targetRef`
- `TransformComponent targetTransformComponent`
- `TransformComponent transformComponent`
- `float viewCone`  
  _final_

#### Methods / Constructors

- **ctor** `contains(attitude)`
- **ctor** `getArchetype(targetRef)`
- **ctor** `getAttitudes(support)`
- **ctor** `getInteractionIterationTarget()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getViewSectorRadians(support)`
- **ctor** `getYaw()`
- **ctor** `if(this.viewCone > 0.0F)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void registerWithSupport(@Nonnull Role role)`  
  _public_
- **ctor** `requireAttitudeCache()`
- **method** `public SensorCanInteract(@Nonnull BuilderSensorCanInteract builder, @Nonnull BuilderSupport support)`

