# server/core/asset/type/gameplay/WorldConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/gameplay/WorldConfig.java`

## Types

### class `WorldConfig`

```java
public class WorldConfig
```

#### Fields

- `boolean allowBlockBreaking`  
  _protected_
- `boolean allowBlockGathering`  
  _protected_
- `boolean allowBlockPlacement`  
  _protected_
- `float blockPlacementFragilityTimer`  
  _protected_
- `BuilderCodec<WorldConfig> CODEC`  
  _final_
- `int daytimeDurationSeconds`  
  _protected_
- `int DEFAULT_DAYTIME_DURATION_SECONDS`  
  _final_
- `int DEFAULT_NIGHTTIME_DURATION_SECONDS`  
  _final_
- `int DEFAULT_TOTAL_DAY_DURATION_SECONDS`  
  _final_
- `int nighttimeDurationSeconds`  
  _protected_
- `SleepConfig sleepConfig`  
  _private_
- `int totalMoonPhases`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `float getBlockPlacementFragilityTimer()`  
  _public_
- **method** `int getDaytimeDurationSeconds()`  
  _public_
- **method** `int getNighttimeDurationSeconds()`  
  _public_
- **method** `SleepConfig getSleepConfig()`  
  _public_
- **method** `int getTotalMoonPhases()`  
  _public_
- **method** `boolean isBlockBreakingAllowed()`  
  _public_
- **method** `boolean isBlockGatheringAllowed()`  
  _public_
- **method** `boolean isBlockPlacementAllowed()`  
  _public_

