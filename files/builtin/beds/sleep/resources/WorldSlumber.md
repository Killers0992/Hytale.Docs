# builtin/beds/sleep/resources/WorldSlumber.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/beds/sleep/resources/WorldSlumber.java`

## Types

### class `WorldSlumber`

```java
final class WorldSlumber implements WorldSleep /* */
```

#### Fields

- `float irlDurationSeconds`  
  _final_
- `float progress`
- `float progressSeconds`  
  _private_
- `Instant startInstant`  
  _final_
- `InstantData startInstantData`  
  _final_
- `Instant targetInstant`  
  _final_
- `InstantData targetInstantData`  
  _final_

#### Methods / Constructors

- **method** `SleepClock createSleepClock()`  
  _public_
- **method** `float getIrlDurationSeconds()`  
  _public_
- **method** `float getProgressSeconds()`  
  _public_
- **method** `Instant getStartInstant()`  
  _public_
- **method** `InstantData getStartInstantData()`  
  _public_
- **method** `Instant getTargetInstant()`  
  _public_
- **method** `InstantData getTargetInstantData()`  
  _public_
- **method** `void incProgressSeconds(float seconds)`  
  _public_
- **ctor** `instantToInstantData(startInstant)`
- **ctor** `instantToInstantData(targetInstant)`
- **ctor** `min(this.progressSeconds, this.irlDurationSeconds)`
- **method** `new SleepClock(this.startInstantData, this.targetInstantData, progress, this.irlDurationSeconds)`
- **method** `public WorldSlumber(Instant startInstant, Instant targetInstant, float irlDurationSeconds)`

