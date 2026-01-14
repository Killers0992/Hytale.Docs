# server/npc/corecomponents/entity/SensorTarget.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/SensorTarget.java`

## Types

### class `SensorTarget`

```java
public class SensorTarget extends SensorWithEntityFilters
```

#### Fields

- `boolean autoUnlockTarget`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `Vector3d position`
- `EntityPositionProvider positionProvider`  
  _final_
- `double range`  
  _final_
- `double squaredDistance`
- `Ref<EntityStore> target`
- `int targetSlot`  
  _final_
- `TransformComponent targetTransformComponent`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clearMarkedEntity(this.targetSlot)`
- **method** `new EntityPositionProvider()`
- **method** `boolean fulfilsRequirements(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull Ref<EntityStore> target, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getAutoUnlockTarget(support)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(target, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getMarkedEntityRef(this.targetSlot)`
- **ctor** `getPosition()`
- **ctor** `getRange(support)`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getTargetSlot(support)`
- **ctor** `if(this.autoUnlockTarget)`
- **ctor** `if(this.range != Double.MAX_VALUE)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `return matchesFilters(ref, target, role, store)`
- **method** `public SensorTarget(@Nonnull BuilderSensorTarget builderSensorTarget, @Nonnull BuilderSupport support)`

