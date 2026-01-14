# builtin/portals/components/voidevent/config/VoidEventConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/components/voidevent/config/VoidEventConfig.java`

## Types

### class `VoidEventConfig`

```java
public class VoidEventConfig
```

#### Fields

- `BuilderCodec<VoidEventConfig> CODEC`  
  _final_
- `int durationSeconds`  
  _private_
- `String musicAmbienceFX`  
  _private_
- `InvasionPortalConfig portalConfig`  
  _private_
- `VoidEventStage[] stages`  
  _private_
- `List<VoidEventStage> stagesSortedByStartTime`  
  _private_

#### Methods / Constructors

- **ctor** `addAll(this.stagesSortedByStartTime, this.stages)`
- **ctor** `build()`
- **method** `int getDurationSeconds()`  
  _public_
- **method** `InvasionPortalConfig getInvasionPortalConfig()`  
  _public_
- **method** `String getMusicAmbienceFX()`  
  _public_
- **method** `int getShouldStartAfterSeconds(int portalTimeLimitSeconds)`  
  _public_
- **method** `VoidEventStage[] getStages()`  
  _public_
- **method** `List<VoidEventStage> getStagesSortedByStartTime()`  
  _public_
- **ctor** `max(10, portalTimeLimitSeconds - this.durationSeconds)`
- **method** `new ObjectArrayList()`
- **method** `void processConfig()`  
  _private_

