# server/core/permissions/commands/PermGroupCommand$PermGroupListCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/PermGroupCommand$PermGroupListCommand.java`

## Types

### class `PermGroupListCommand`

```java
class PermGroupListCommand extends CommandBase /* */
```

#### Fields

- `String group`
- `RequiredArg<String> groupArg`  
  _final_
- `Set<Message> groupPermissions`
- `Message header`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **method** `public PermGroupListCommand()`
- **ctor** `super("list", "server.commands.perm.group.list.desc")`

