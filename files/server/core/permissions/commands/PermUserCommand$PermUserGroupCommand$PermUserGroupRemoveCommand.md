# server/core/permissions/commands/PermUserCommand$PermUserGroupCommand$PermUserGroupRemoveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/PermUserCommand$PermUserGroupCommand$PermUserGroupRemoveCommand.java`

## Types

### class `PermUserGroupRemoveCommand`

```java
class PermUserGroupRemoveCommand extends CommandBase /* */
```

#### Fields

- `String group`
- `RequiredArg<String> groupArg`  
  _final_
- `UUID uuid`
- `RequiredArg<UUID> uuidArg`  
  _final_

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **method** `public PermUserGroupRemoveCommand()`
- **ctor** `removeUserFromGroup(uuid, group)`
- **ctor** `super("remove", "server.commands.perm.user.group.remove.desc")`

