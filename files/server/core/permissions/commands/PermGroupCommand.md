# server/core/permissions/commands/PermGroupCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/PermGroupCommand.java`

## Types

### class `PermGroupCommand`

```java
public class PermGroupCommand extends AbstractCommandCollection /* */
```

#### Fields

- `String group`
- `String group`
- `String group`
- `RequiredArg<String> groupArg`  
  _final_
- `RequiredArg<String> groupArg`  
  _final_
- `RequiredArg<String> groupArg`  
  _final_
- `Set<Message> groupPermissions`
- `Message header`
- `HashSet<String> permissions`
- `HashSet<String> permissions`
- `RequiredArg<List<String>> permissionsArg`  
  _final_
- `RequiredArg<List<String>> permissionsArg`  
  _final_

#### Methods / Constructors

- **ctor** `addGroupPermission(group, permissions)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **method** `public PermGroupAddCommand()`
- **method** `public PermGroupCommand()`
- **method** `public PermGroupListCommand()`
- **method** `public PermGroupRemoveCommand()`
- **ctor** `removeGroupPermission(group, permissions)`
- **ctor** `super("group", "server.commands.perm.group.desc")`
- **ctor** `super("list", "server.commands.perm.group.list.desc")`
- **ctor** `super("add", "server.commands.perm.group.add.desc")`
- **ctor** `super("remove", "server.commands.perm.group.remove.desc")`

### class `PermGroupListCommand`

```java
static class PermGroupListCommand extends CommandBase /* */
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

### class `PermGroupAddCommand`

```java
static class PermGroupAddCommand extends CommandBase /* */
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

### class `PermGroupRemoveCommand`

```java
static class PermGroupRemoveCommand extends CommandBase /* */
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

