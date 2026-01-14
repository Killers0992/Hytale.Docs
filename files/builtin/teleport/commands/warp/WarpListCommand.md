# builtin/teleport/commands/warp/WarpListCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/warp/WarpListCommand.java`

## Types

### class `WarpListCommand`

```java
public class WarpListCommand extends CommandBase /* */
```

#### Fields

- `int i`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_LIST_ENTRY`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_LIST_HEADER`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_NO_WARPS`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_NOT_LOADED`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_PAGE_NUM_TOO_HIGH`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_PAGE_NUM_TOO_LOW`  
  _final_
- `ObjectArrayList objectArrayList`
- `List<Warp> page`
- `OptionalArg<Integer> pageArg`  
  _final_
- `int pageNumber`
- `List<List<Warp>> paginated`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `World playerWorld`
- `Ref<EntityStore> ref`
- `int startIndex`
- `Store<EntityStore> store`
- `Warp> warps`
- `int WARPS_PER_LIST_PAGE`  
  _final_

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(Warp w : page)`
- **ctor** `get(pageNumber - 1)`
- **ctor** `getStore()`
- **ctor** `getWarps()`
- **ctor** `getWorld()`
- **ctor** `if(pageNumber < 1)`
- **ctor** `senderAsPlayerRef()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_WARP_NOT_LOADED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_WARP_NO_WARPS)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_WARP_PAGE_NUM_TOO_HIGH)`
- **ctor** `super("list", "server.commands.warp.list.desc")`
- **ctor** `translation("server.commands.teleport.warp.notLoaded")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.teleport.warp.noWarps")`
- **ctor** `translation("server.commands.teleport.warp.pageNumTooLow")`
- **ctor** `translation("server.commands.teleport.warp.pageNumTooHigh")`
- **ctor** `translation("server.commands.teleport.warp.listHeader")`
- **ctor** `translation("server.commands.teleport.warp.listEntry")`
- **method** `public WarpListCommand()`

