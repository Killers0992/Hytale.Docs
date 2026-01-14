# builtin/beds/sleep/systems/world/UpdateWorldSlumberSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/beds/sleep/systems/world/UpdateWorldSlumberSystem.java`

## Types

### class `UpdateWorldSlumberSystem`

```java
public class UpdateWorldSlumberSystem extends TickingSystem<EntityStore>
```

#### Fields

- `return false`
- `return false`
- `Iterator<PlayerRef> iterator`
- `PlayerRef playerRef`
- `Collection<PlayerRef> playerRefs`
- `float progress`
- `long progressNanos`
- `Ref<EntityStore> ref`
- `boolean sleepingIsOver`
- `PlayerSleep sleepState`
- `WorldSlumber slumber`
- `PlayerSomnolence somnolence`
- `PlayerSomnolence somnolence`
- `WorldTimeResource timeResource`
- `long totalNanos`
- `return true`
- `Instant wakeUpTime`
- `World world`
- `World world`
- `WorldSleep worldSleep`
- `WorldSomnolence worldSomnolence`

#### Methods / Constructors

- **ctor** `computeWakeupTime(slumber)`
- **method** `Instant computeWakeupTime(WorldSlumber slumber)`  
  _static_
- **ctor** `getIrlDurationSeconds()`
- **ctor** `getPlayerRefs()`
- **ctor** `getReferenceTo(index)`
- **ctor** `getSleepState()`
- **ctor** `getState()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(worldSleep instanceof WorldSlumber)`
- **ctor** `if(!sleepingIsOver)`
- **ctor** `incProgressSeconds(dt)`
- **method** `boolean isSomeoneAwake(ComponentAccessor<EntityStore> store)`  
  _static_
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `plusNanos(progressNanos)`
- **ctor** `setGameTime(wakeUpTime, world, store)`
- **method** `void tick(float dt, int systemIndex, @NonNullDecl Store<EntityStore> store)`  
  _public_
- **ctor** `toNanos()`

