# server/npc/corecomponents/world/SensorLeash.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/SensorLeash.java`

## Types

### class `SensorLeash`

```java
public class SensorLeash extends SensorBase /* */
```

#### Fields

- `return false`
- `return false`
- `Vector3d leashPoint`
- `NPCEntity npcComponent`
- `PositionProvider positionProvider`  
  _final_
- `double range`  
  _final_
- `double rangeSq`  
  _final_
- `TransformComponent transformComponent`
- `return true`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `getLeashPoint()`
- **ctor** `getRange(builderSupport)`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `new PositionProvider()`
- **method** `public SensorLeash(@Nonnull BuilderSensorLeash builderSensorLeash, @Nonnull BuilderSupport builderSupport)`
- **ctor** `setTarget(leashPoint)`

