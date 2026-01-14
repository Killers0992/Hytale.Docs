# server/core/universe/world/commands/worldconfig/WorldPauseCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/worldconfig/WorldPauseCommand.java`

## Types

### class `WorldPauseCommand`

```java
public class WorldPauseCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_PAUSE_TOO_MANY_PLAYERS`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_COMMANDS_PAUSE_TOO_MANY_PLAYERS)`
- **ctor** `super("pause", "server.commands.pause.desc")`
- **ctor** `translation("server.commands.pause.tooManyPlayers")`
- **method** `public WorldPauseCommand()`

