# server/core/command/commands/server/KickCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/KickCommand.java`

## Types

### class `KickCommand`

```java
public class KickCommand extends CommandBase /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_KICK_SUCCESS`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `PlayerRef playerToKick`

#### Methods / Constructors

- **ctor** `disconnect("You were kicked.")`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **method** `public KickCommand()`
- **ctor** `super("kick", "server.commands.kick.desc")`
- **ctor** `translation("server.commands.kick.success")`

