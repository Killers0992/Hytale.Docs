# builtin/beds/BedsPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/beds/BedsPlugin.java`

## Types

### class `BedsPlugin`

```java
public class BedsPlugin extends JavaPlugin
```

#### Fields

- `return instance`
- `BedsPlugin instance`  
  _static_
- `PlayerSomnolence> playerSomnolenceComponentType`
- `SleepTracker> sleepTrackerComponentType`
- `WorldSomnolence> worldSomnolenceResourceType`

#### Methods / Constructors

- **method** `public BedsPlugin(JavaPluginInit init)`
- **method** `BedsPlugin getInstance()`  
  _static_
- **method** `PlayerSomnolence> getPlayerSomnolenceComponentType()`
- **method** `SleepTracker> getSleepTrackerComponentType()`
- **method** `WorldSomnolence> getWorldSomnolenceResourceType()`
- **ctor** `register("Bed", BedInteraction.class, BedInteraction.CODEC)`
- **ctor** `registerComponent(PlayerSomnolence.class, PlayerSomnolence::new)`
- **ctor** `registerComponent(SleepTracker.class, SleepTracker::new)`
- **ctor** `registerResource(WorldSomnolence.class, WorldSomnolence::new)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`

