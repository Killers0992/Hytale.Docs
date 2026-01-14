# server/core/permissions/commands/PermUserCommand$PermUserGroupCommand$PermUserGroupListCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/PermUserCommand$PermUserGroupCommand$PermUserGroupListCommand.java`

## Types

### class `PermUserGroupListCommand`

```java
class PermUserGroupListCommand extends CommandBase /* */
```

#### Fields

- `Set<Message> groups`
- `Message header`
- `UUID uuid`
- `RequiredArg<UUID> uuidArg`  
  _final_

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **method** `public PermUserGroupListCommand()`
- **ctor** `super("list", "server.commands.perm.user.group.list.desc")`

