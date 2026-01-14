# server/core/command/commands/debug/server/ServerDumpCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/server/ServerDumpCommand.java`

## Types

### class `ServerDumpCommand`

```java
public class ServerDumpCommand extends CommandBase /* */
```

#### Fields

- `Path file`
- `FlagArg jsonFlag`  
  _final_
- `Message MESSAGE_COMMANDS_SERVER_DUMP_DUMPING_STATE`  
  _final_
- `Path path`

#### Methods / Constructors

- **ctor** `catch(IOException e)`
- **ctor** `dump(false, false)`
- **ctor** `dumpToJson()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_COMMANDS_SERVER_DUMP_DUMPING_STATE)`
- **method** `public ServerDumpCommand()`
- **ctor** `sneakyThrow(e)`
- **ctor** `super("dump", "server.commands.server.dump.desc")`
- **ctor** `translation("server.commands.server.dump.dumpingState")`
- **ctor** `withFlagArg("json", "server.commands.server.dump.json.desc")`

