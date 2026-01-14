# server/core/permissions/commands/op/OpRemoveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/op/OpRemoveCommand.java`

## Types

### class `OpRemoveCommand`

```java
public class OpRemoveCommand extends CommandBase /* */
```

#### Fields

- `Message displayMessage`
- `Set<String> groups`
- `Message MESSAGE_COMMANDS_OP_NOT_OP`  
  _final_
- `Message MESSAGE_COMMANDS_OP_REMOVED`  
  _final_
- `Message MESSAGE_COMMANDS_OP_REMOVED_TARGET`  
  _final_
- `String opGroup`
- `PlayerRef oppedPlayerRef`
- `PermissionsModule permissionsModule`
- `RequiredArg<UUID> playerArg`  
  _final_
- `String rawInput`
- `UUID uuid`

#### Methods / Constructors

- **ctor** `bold(true)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get()`
- **ctor** `getGroupsForUser(uuid)`
- **ctor** `getPlayer(uuid)`
- **ctor** `if(oppedPlayerRef != null)`
- **method** `public OpRemoveCommand()`
- **ctor** `removeUserFromGroup(uuid, "OP")`
- **ctor** `sendMessage(MESSAGE_COMMANDS_OP_REMOVED_TARGET)`
- **ctor** `super("remove", "server.commands.op.remove.desc")`
- **ctor** `translation("server.commands.op.removed")`
- **ctor** `translation("server.commands.op.removed.target")`
- **ctor** `translation("server.commands.op.notOp")`

