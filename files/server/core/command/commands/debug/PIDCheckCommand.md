# server/core/command/commands/debug/PIDCheckCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/PIDCheckCommand.java`

## Types

### class `PIDCheckCommand`

```java
public class PIDCheckCommand extends CommandBase /* */
```

#### Fields

- `int i`
- `Message message`
- `Message MESSAGE_COMMANDS_PID_CHECK_SINGLEPLAYER_ONLY`  
  _final_
- `int pid`
- `OptionalArg<Integer> pidArg`  
  _final_
- `Message runningMessage`
- `FlagArg singleplayerFlag`  
  _final_

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `if(!Constants.SINGLEPLAYER)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **method** `public PIDCheckCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_PID_CHECK_SINGLEPLAYER_ONLY)`
- **ctor** `super("pidcheck", "server.commands.pidcheck.desc")`
- **ctor** `translation("server.commands.pidcheck.singlePlayerOnly")`
- **ctor** `withFlagArg("singleplayer", "server.commands.pidcheck.singleplayer.desc")`

