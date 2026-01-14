# server/core/permissions/commands/PermUserCommand$PermUserRemoveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/PermUserCommand$PermUserRemoveCommand.java`

## Types

### class `PermUserRemoveCommand`

```java
class PermUserRemoveCommand extends CommandBase /* */
```

#### Fields

- `HashSet<String> permissions`
- `RequiredArg<List<String>> permissionsArg`  
  _final_
- `UUID uuid`
- `RequiredArg<UUID> uuidArg`  
  _final_

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **method** `public PermUserRemoveCommand()`
- **ctor** `removeUserPermission(uuid, permissions)`
- **ctor** `super("remove", "server.commands.perm.user.remove.desc")`

