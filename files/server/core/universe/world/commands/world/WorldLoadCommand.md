# server/core/universe/world/commands/world/WorldLoadCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/world/WorldLoadCommand.java`

## Types

### class `WorldLoadCommand`

```java
public class WorldLoadCommand extends CommandBase /* */
```

#### Fields

- `String name`
- `RequiredArg<String> nameArg`  
  _final_
- `return null`
- `CommandSender sender`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `log("Failed to load world '%s'", name)`
- **ctor** `sender()`
- **ctor** `super("load", "server.commands.loadworld.desc")`
- **method** `public WorldLoadCommand()`

