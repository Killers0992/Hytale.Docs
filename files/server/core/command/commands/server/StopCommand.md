# server/core/command/commands/server/StopCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/StopCommand.java`

## Types

### class `StopCommand`

```java
public class StopCommand extends CommandBase /* */
```

#### Fields

- `FlagArg crashFlag`  
  _final_
- `Message MESSAGE_COMMANDS_STOP_SUCCESS`  
  _final_

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "shutdown" })`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_COMMANDS_STOP_SUCCESS)`
- **ctor** `shutdownServer(ShutdownReason.CRASH)`
- **ctor** `shutdownServer()`
- **method** `public StopCommand()`
- **ctor** `super("stop", "server.commands.stop.desc")`
- **ctor** `translation("server.commands.stop.success")`
- **ctor** `withFlagArg("crash", "server.commands.stop.crash.desc")`

