# server/core/asset/type/gameplay/SleepConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/gameplay/SleepConfig.java`

## Types

### class `SleepConfig`

```java
public class SleepConfig
```

#### Fields

- `double[] allowedSleepHoursRange`  
  _private_
- `BuilderCodec<SleepConfig> CODEC`  
  _final_
- `float currentHour`
- `SleepConfig DEFAULT`  
  _final_
- `int hour`
- `float hour`
- `double hoursUntilSleep`
- `double max`
- `double min`
- `int minute`
- `return null`
- `long seconds`
- `double sleepStartHour`
- `double sleepStartHour`
- `return true`
- `float wakeUpHour`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Duration computeDurationUntilSleep(LocalDateTime now)`  
  _public_
- **method** `double[] getAllowedSleepHoursRange()`  
  _public_
- **ctor** `getFractionalHourOfDay(gameTime)`
- **ctor** `getFractionalHourOfDay(now)`
- **method** `float getFractionalHourOfDay(LocalDateTime dateTime)`  
  _static_
- **method** `LocalTime getSleepStartTime()`  
  _public_
- **method** `float getWakeUpHour()`  
  _public_
- **method** `boolean isWithinSleepHoursRange(LocalDateTime gameTime)`  
  _public_
- **ctor** `of(hour, minute)`
- **ctor** `ofSeconds(seconds)`
- **method** `new SleepConfig()`

