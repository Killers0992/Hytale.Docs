# server/core/permissions/commands/PermUserCommand$PermUserListCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/PermUserCommand$PermUserListCommand.java`

## Types

### class `PermUserListCommand`

```java
class PermUserListCommand extends CommandBase /* */
```

#### Fields

- `Message header`
- `Set<Message> userPermissions`
- `UUID uuid`
- `RequiredArg<UUID> uuidArg`  
  _final_

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **method** `public PermUserListCommand()`
- **ctor** `super("list", "server.commands.perm.user.list.desc")`

