# server/npc/corecomponents/timer/ActionTimer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/timer/ActionTimer.java`

## Types

### class `ActionTimer`

```java
public class ActionTimer extends ActionBase
```

#### Fields

- `Timer.TimerAction action`  
  _final_
- `double increaseValue`  
  _protected_
- `double maxStartValue`  
  _protected_
- `double maxValue`  
  _protected_
- `double minRestartValue`  
  _protected_
- `double minStartValue`  
  _protected_
- `boolean modifyRepeating`  
  _protected_
- `double rate`  
  _protected_
- `boolean repeating`  
  _protected_
- `double[] restartValueRange`
- `double[] restartValueRange`
- `double[] startValueRange`
- `Timer timer`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `public ActionTimer(@Nonnull BuilderActionTimer builderActionTimer, @Nonnull BuilderSupport builderSupport)`
- **method** `public ActionTimer(@Nonnull BuilderActionTimerStart builderActionTimerStart, @Nonnull BuilderSupport builderSupport)`
- **method** `public ActionTimer(@Nonnull BuilderActionTimerModify builderActionTimerModify, @Nonnull BuilderSupport builderSupport)`
- **method** `public ActionTimer(BuilderActionTimerPause builderActionTimerPause, @Nonnull BuilderSupport builderSupport)`
- **method** `public ActionTimer(BuilderActionTimerStop builderActionTimerStop, @Nonnull BuilderSupport builderSupport)`
- **method** `public ActionTimer(BuilderActionTimerContinue builderActionTimerContinue, @Nonnull BuilderSupport builderSupport)`
- **method** `public ActionTimer(BuilderActionTimerRestart builderActionTimerRestart, @Nonnull BuilderSupport builderSupport)`
- **ctor** `addValue(this.increaseValue)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `executeContinueAction()`
- **method** `void executeContinueAction()`  
  _protected_
- **ctor** `executeModifyAction()`
- **method** `void executeModifyAction()`  
  _protected_
- **ctor** `executePauseAction()`
- **method** `void executePauseAction()`  
  _protected_
- **ctor** `executeRestartAction()`
- **method** `void executeRestartAction()`  
  _protected_
- **ctor** `executeStartAction()`
- **method** `void executeStartAction()`  
  _protected_
- **ctor** `executeStopAction()`
- **method** `void executeStopAction()`  
  _protected_
- **ctor** `getIncreaseValue(builderSupport)`
- **ctor** `getRate(builderSupport)`
- **ctor** `getRate(builderSupport)`
- **ctor** `getRestartValueRange(builderSupport)`
- **ctor** `getRestartValueRange(builderSupport)`
- **ctor** `getSetValue(builderSupport)`
- **ctor** `getStartValueRange(builderSupport)`
- **ctor** `getTimer(builderSupport)`
- **ctor** `getTimerAction()`
- **ctor** `isModifyRepeating()`
- **ctor** `isRepeating(builderSupport)`
- **ctor** `isRepeating(builderSupport)`
- **ctor** `pause()`
- **ctor** `restart()`
- **ctor** `resume()`
- **ctor** `setMaxValue(this.maxValue)`
- **ctor** `setMinRestartValue(this.minRestartValue)`
- **ctor** `setRate(this.rate)`
- **ctor** `setRepeating(this.repeating)`
- **ctor** `setValue(this.minStartValue)`
- **ctor** `start(this.minStartValue, this.maxStartValue, this.minRestartValue, this.maxValue, this.rate, this.repeating)`
- **ctor** `stop()`
- **ctor** `switch(this.action)`

