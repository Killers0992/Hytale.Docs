# server/core/permissions/commands/PermGroupCommand$PermGroupAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/PermGroupCommand$PermGroupAddCommand.java`

## Types

### class `PermGroupAddCommand`

```java
class PermGroupAddCommand extends CommandBase /* */
```

#### Fields

- `String group`
- `RequiredArg<String> groupArg`  
  _final_
- `HashSet<String> permissions`
- `RequiredArg<List<String>> permissionsArg`  
  _final_

#### Methods / Constructors

- **ctor** `addGroupPermission(group, permissions)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **method** `public PermGroupAddCommand()`
- **ctor** `super("add", "server.commands.perm.group.add.desc")`

