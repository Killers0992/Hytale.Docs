# server/core/permissions/commands/op/OpAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/op/OpAddCommand.java`

## Types

### class `OpAddCommand`

```java
public class OpAddCommand extends CommandBase /* */
```

#### Fields

- `Message displayMessage`
- `Set<String> groups`
- `Message MESSAGE_COMMANDS_OP_ADDED`  
  _final_
- `Message MESSAGE_COMMANDS_OP_ADDED_TARGET`  
  _final_
- `Message MESSAGE_COMMANDS_OP_ALREADY`  
  _final_
- `String opGroup`
- `PlayerRef oppedPlayerRef`
- `PermissionsModule permissionsModule`
- `RequiredArg<UUID> playerArg`  
  _final_
- `String rawInput`
- `UUID uuid`

#### Methods / Constructors

- **ctor** `addUserToGroup(uuid, "OP")`
- **ctor** `bold(true)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get()`
- **ctor** `getGroupsForUser(uuid)`
- **ctor** `getPlayer(uuid)`
- **method** `public OpAddCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_OP_ADDED_TARGET)`
- **ctor** `super("add", "server.commands.op.add.desc")`
- **ctor** `translation("server.commands.op.added")`
- **ctor** `translation("server.commands.op.added.target")`
- **ctor** `translation("server.commands.op.already")`

