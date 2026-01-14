# server/core/permissions/commands/PermUserCommand$PermUserAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/PermUserCommand$PermUserAddCommand.java`

## Types

### class `PermUserAddCommand`

```java
class PermUserAddCommand extends CommandBase /* */
```

#### Fields

- `HashSet<String> permissions`
- `RequiredArg<List<String>> permissionsArg`  
  _final_
- `UUID uuid`
- `RequiredArg<UUID> uuidArg`  
  _final_

#### Methods / Constructors

- **ctor** `addUserPermission(uuid, permissions)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **method** `public PermUserAddCommand()`
- **ctor** `super("add", "server.commands.perm.user.add.desc")`

