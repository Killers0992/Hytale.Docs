# builtin/teleport/commands/warp/WarpReloadCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/warp/WarpReloadCommand.java`

## Types

### class `WarpReloadCommand`

```java
public class WarpReloadCommand extends CommandBase /* */
```

#### Fields

- `HytaleLogger logger`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_FAILED_TO_RELOAD`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_NOT_LOADED`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_RELOADED`  
  _final_
- `Warp> warps`

#### Methods / Constructors

- **ctor** `catch(Throwable t)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `forEnclosingClass()`
- **ctor** `getWarps()`
- **ctor** `loadWarps()`
- **ctor** `log("Failed to reload warps:")`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_WARP_NOT_LOADED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_WARP_FAILED_TO_RELOAD)`
- **ctor** `super("reload", "server.commands.warp.reload.desc")`
- **ctor** `translation("server.commands.teleport.warp.notLoaded")`
- **ctor** `translation("server.commands.teleport.warp.reloaded")`
- **ctor** `translation("server.commands.teleport.warp.failedToReload")`
- **method** `public WarpReloadCommand()`

