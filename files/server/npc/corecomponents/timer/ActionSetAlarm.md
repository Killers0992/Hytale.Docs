# server/npc/corecomponents/timer/ActionSetAlarm.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/timer/ActionSetAlarm.java`

## Types

### class `ActionSetAlarm`

```java
public class ActionSetAlarm extends ActionBase
```

#### Fields

- `Alarm alarm`  
  _final_
- `boolean cancel`  
  _final_
- `TemporalAmount[] durations`
- `Instant max`
- `TemporalAmount minDuration`  
  _final_
- `long randomVariation`  
  _final_
- `return true`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **method** `public ActionSetAlarm(@Nonnull BuilderActionSetAlarm builder, @Nonnull BuilderSupport support)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getAlarm(support)`
- **ctor** `getDurationRange(support)`
- **ctor** `getEpochSecond()`
- **ctor** `if(this.cancel)`
- **ctor** `plus(durations[1])`

