# server/npc/corecomponents/entity/SensorKill.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/SensorKill.java`

## Types

### class `SensorKill`

```java
public class SensorKill extends SensorBase
```

#### Fields

- `DamageData damageData`
- `return false`
- `return false`
- `return false`
- `return false`
- `Vector3d killPosition`
- `NPCEntity npcComponent`
- `PositionProvider positionProvider`  
  _final_
- `Ref<EntityStore> targetRef`
- `int targetSlot`  
  _final_
- `return true`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `getAnyKilled()`
- **ctor** `getDamageData()`
- **ctor** `getKillPosition(targetRef)`
- **ctor** `getMarkedEntityRef(this.targetSlot)`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getTargetSlot(support)`
- **ctor** `if(this.targetSlot >= 0)`
- **ctor** `if(targetRef == null)`
- **ctor** `if(killPosition == null)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `new PositionProvider()`
- **method** `public SensorKill(@Nonnull BuilderSensorKill builder, @Nonnull BuilderSupport support)`
- **ctor** `setTarget(killPosition)`

