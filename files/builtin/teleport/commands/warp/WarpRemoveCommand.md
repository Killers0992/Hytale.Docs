# builtin/teleport/commands/warp/WarpRemoveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/warp/WarpRemoveCommand.java`

## Types

### class `WarpRemoveCommand`

```java
public class WarpRemoveCommand extends CommandBase
```

#### Fields

- `Message MESSAGE_COMMANDS_TELEPORT_WARP_NOT_LOADED`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_REMOVED_WARP`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_UNKNOWN_WARP`  
  _final_
- `RequiredArg<String> nameArg`  
  _final_
- `Warp old`
- `Store<EntityStore> store`
- `World targetWorld`
- `TeleportPlugin.WarpComponent> warpComponentType`
- `String warpName`
- `Warp> warps`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getComponentType()`
- **ctor** `getStore()`
- **ctor** `getWarps()`
- **ctor** `if(old == null)`
- **ctor** `if(targetWorld != null)`
- **ctor** `remove(warpName)`
- **ctor** `saveWarps()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_WARP_NOT_LOADED)`
- **ctor** `super("remove", "server.commands.warp.remove.desc")`
- **ctor** `toLowerCase()`
- **ctor** `translation("server.commands.teleport.warp.notLoaded")`
- **ctor** `translation("server.commands.teleport.warp.unknownWarp")`
- **ctor** `translation("server.commands.teleport.warp.removedWarp")`
- **method** `public WarpRemoveCommand()`

