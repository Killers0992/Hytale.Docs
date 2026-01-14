# server/npc/corecomponents/world/SensorLight.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/SensorLight.java`

## Types

### class `SensorLight`

```java
public class SensorLight extends SensorBase
```

#### Fields

- `Ref<EntityStore> entityReference`
- `return false`
- `return false`
- `LightRangePredicate lightRangePredicate`  
  _final_
- `return null`
- `TransformComponent transformComponent`
- `int useTargetSlot`  
  _final_
- `World world`

#### Methods / Constructors

- **ctor** `getMarkedEntityRef(this.useTargetSlot)`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getUsedTargetSlot(builderSupport)`
- **ctor** `getWorld()`
- **ctor** `if(this.useTargetSlot >= 0)`
- **method** `new LightRangePredicate()`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public SensorLight(@Nonnull BuilderSensorLight builderSensorLight, @Nonnull BuilderSupport builderSupport)`

