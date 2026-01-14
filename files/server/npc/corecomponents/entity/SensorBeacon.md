# server/npc/corecomponents/entity/SensorBeacon.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/SensorBeacon.java`

## Types

### class `SensorBeacon`

```java
public class SensorBeacon extends SensorBase
```

#### Fields

- `BeaconSupport beaconSupportComponent`
- `boolean consume`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `int messageIndex`  
  _final_
- `Vector3d position`
- `EntityPositionProvider positionProvider`  
  _final_
- `double range`  
  _final_
- `Ref<EntityStore> target`
- `Vector3d targetPosition`
- `Ref<EntityStore> targetRef`
- `int targetSlot`  
  _final_
- `TransformComponent targetTransformComponent`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `return true`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `new EntityPositionProvider()`
- **ctor** `getComponent(targetRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getMessageSlot(builderSupport)`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getRange(builderSupport)`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getTargetSlot(builderSupport)`
- **ctor** `if(beaconSupportComponent == null)`
- **ctor** `if(target == null)`
- **ctor** `if(this.targetSlot >= 0)`
- **ctor** `isConsume()`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `peekMessage(this.messageIndex)`
- **method** `public SensorBeacon(@Nonnull BuilderSensorBeacon builderSensorBeacon, @Nonnull BuilderSupport builderSupport)`
- **ctor** `setMarkedEntity(this.targetSlot, targetRef)`

