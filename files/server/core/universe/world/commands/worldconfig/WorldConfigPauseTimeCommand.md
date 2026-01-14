# server/core/universe/world/commands/worldconfig/WorldConfigPauseTimeCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/worldconfig/WorldConfigPauseTimeCommand.java`

## Types

### class `WorldConfigPauseTimeCommand`

```java
public class WorldConfigPauseTimeCommand extends AbstractWorldCommand /* */
```

#### Fields

- `boolean timePause`
- `Message timePausedMessage`
- `WorldConfig worldConfig`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getWorldConfig()`
- **ctor** `isGameTimePaused()`
- **ctor** `markChanged()`
- **method** `void pauseTime(@Nonnull CommandSender commandSender, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `setGameTimePaused(timePause)`
- **ctor** `super("pausetime", "server.commands.pausetime.desc")`
- **ctor** `translation(timePause ? "server.general.paused" : "server.general.resumed")`
- **method** `public WorldConfigPauseTimeCommand()`

