# server/core/permissions/commands/PermGroupCommand$PermGroupRemoveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/PermGroupCommand$PermGroupRemoveCommand.java`

## Types

### class `PermGroupRemoveCommand`

```java
class PermGroupRemoveCommand extends CommandBase /* */
```

#### Fields

- `String group`
- `RequiredArg<String> groupArg`  
  _final_
- `HashSet<String> permissions`
- `RequiredArg<List<String>> permissionsArg`  
  _final_

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **method** `public PermGroupRemoveCommand()`
- **ctor** `removeGroupPermission(group, permissions)`
- **ctor** `super("remove", "server.commands.perm.group.remove.desc")`

