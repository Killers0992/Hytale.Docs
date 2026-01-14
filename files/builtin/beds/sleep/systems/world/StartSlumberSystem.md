# builtin/beds/sleep/systems/world/StartSlumberSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/beds/sleep/systems/world/StartSlumberSystem.java`

## Types

### class `StartSlumberSystem`

```java
public class StartSlumberSystem extends DelayedSystem<EntityStore>
```

#### Fields

- `return false`
- `return false`
- `float fractionalHour`
- `int hours`
- `long hours`
- `float irlSeconds`
- `LocalDateTime ldt`
- `long ms`
- `Duration NODDING_OFF_DURATION`  
  _final_
- `Instant now`
- `Collection<PlayerRef> playerRefs`
- `Collection<PlayerRef> playerRefs`
- `Ref<EntityStore> ref`
- `double seconds`
- `Instant target`
- `WorldTimeResource timeResource`
- `return true`
- `Duration WAKE_UP_AUTOSLEEP_DELAY`  
  _final_
- `float wakeUpHour`
- `LocalDateTime wakeUpTime`
- `World world`
- `World world`
- `WorldSomnolence worldSomnolence`
- `WorldSleep worldState`

#### Methods / Constructors

- **ctor** `ceil(seconds)`
- **ctor** `checkIfEveryoneIsReadyToSleep(store)`
- **method** `void checkIfEveryoneIsReadyToSleep(Store<EntityStore> store)`  
  _private_
- **ctor** `computeIrlSeconds(now, target)`
- **method** `float computeIrlSeconds(Instant startInstant, Instant targetInstant)`  
  _static_
- **ctor** `computeWakeupInstant(now, wakeUpHour)`
- **method** `Instant computeWakeupInstant(Instant now, float wakeUpHour)`  
  _private_
- **method** `void delayedTick(float dt, int systemIndex, @NonNullDecl Store<EntityStore> store)`  
  _public_
- **ctor** `for(PlayerRef playerRef : playerRefs)`
- **ctor** `getGameTime()`
- **ctor** `getPlayerRefs()`
- **ctor** `getPlayerRefs()`
- **ctor** `getReferenceTo(index)`
- **ctor** `getState()`
- **ctor** `getWakeUpHour()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(worldState != WorldSleep.Awake.INSTANCE)`
- **method** `boolean isEveryoneReadyToSleep(ComponentAccessor<EntityStore> store)`  
  _private_
- **method** `boolean isReadyToSleep(ComponentAccessor<EntityStore> store, Ref<EntityStore> ref)`  
  _static_
- **ctor** `max(3.0D, hours / 6.0D)`
- **ctor** `ofHours(1L)`
- **ctor** `ofInstant(now, ZoneOffset.UTC)`
- **ctor** `ofMillis(3200L)`
- **ctor** `plusDays(1L)`
- **method** `public StartSlumberSystem()`
- **ctor** `super(0.3F)`
- **ctor** `toHours(ms)`
- **ctor** `toInstant(ZoneOffset.UTC)`
- **ctor** `toMillis()`

