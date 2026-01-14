# server/core/command/commands/debug/server/ServerGCCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/server/ServerGCCommand.java`

## Types

### class `ServerGCCommand`

```java
public class ServerGCCommand extends CommandBase /* */
```

#### Fields

- `long after`
- `long before`
- `long freedBytes`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `freeMemory()`
- **ctor** `freeMemory()`
- **ctor** `gc()`
- **ctor** `if(freedBytes >= 0L)`
- **method** `public ServerGCCommand()`
- **ctor** `super("gc", "server.commands.server.gc.desc")`

