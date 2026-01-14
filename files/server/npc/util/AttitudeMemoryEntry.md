# server/npc/util/AttitudeMemoryEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/AttitudeMemoryEntry.java`

## Types

### class `AttitudeMemoryEntry`

```java
public class AttitudeMemoryEntry implements Tickable /* */
```

#### Fields

- `Attitude attitudeOverride`  
  _final_
- `double initialDuration`  
  _final_
- `double remainingDuration`  
  _private_

#### Methods / Constructors

- **method** `public AttitudeMemoryEntry(Attitude attitudeOverride, double initialDuration)`
- **method** `Attitude getAttitudeOverride()`  
  _public_
- **method** `double getInitialDuration()`  
  _public_
- **method** `double getRemainingDuration()`  
  _public_
- **method** `boolean isExpired()`  
  _public_
- **ctor** `max(this.remainingDuration - dt, 0.0D)`
- **ctor** `return(this.remainingDuration <= 0.0D)`
- **method** `void tick(float dt)`  
  _public_

