# server/npc/corecomponents/timer/SensorTimer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/timer/SensorTimer.java`

## Types

### class `SensorTimer`

```java
public class SensorTimer extends SensorBase
```

#### Fields

- `return false`
- `double maxTimeRemaining`  
  _final_
- `double minTimeRemaining`  
  _final_
- `return null`
- `Timer timer`  
  _final_
- `Timer.TimerState timerState`  
  _final_
- `double[] timerThresholds`

#### Methods / Constructors

- **ctor** `getRemainingTimeRange(builderSupport)`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getTimer(builderSupport)`
- **ctor** `getTimerState()`
- **method** `boolean isBetween(double value)`  
  _protected_
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `return(value >= this.minTimeRemaining && value <= this.maxTimeRemaining)`
- **method** `public SensorTimer(@Nonnull BuilderSensorTimer builderSensorTimer, @Nonnull BuilderSupport builderSupport)`

