# server/core/permissions/commands/PermUserCommand$PermUserGroupCommand$PermUserGroupAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/PermUserCommand$PermUserGroupCommand$PermUserGroupAddCommand.java`

## Types

### class `PermUserGroupAddCommand`

```java
class PermUserGroupAddCommand extends CommandBase /* */
```

#### Fields

- `String group`
- `RequiredArg<String> groupArg`  
  _final_
- `UUID uuid`
- `RequiredArg<UUID> uuidArg`  
  _final_

#### Methods / Constructors

- **ctor** `addUserToGroup(uuid, group)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **method** `public PermUserGroupAddCommand()`
- **ctor** `super("add", "server.commands.perm.user.group.add.desc")`

