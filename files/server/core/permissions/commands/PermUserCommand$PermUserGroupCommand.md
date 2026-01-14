# server/core/permissions/commands/PermUserCommand$PermUserGroupCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/PermUserCommand$PermUserGroupCommand.java`

## Types

### class `PermUserGroupCommand`

```java
class PermUserGroupCommand extends AbstractCommandCollection /* */
```

#### Fields

- `String group`
- `String group`
- `RequiredArg<String> groupArg`  
  _final_
- `RequiredArg<String> groupArg`  
  _final_
- `Set<Message> groups`
- `Message header`
- `UUID uuid`
- `UUID uuid`
- `UUID uuid`
- `RequiredArg<UUID> uuidArg`  
  _final_
- `RequiredArg<UUID> uuidArg`  
  _final_
- `RequiredArg<UUID> uuidArg`  
  _final_

#### Methods / Constructors

- **ctor** `addUserToGroup(uuid, group)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **method** `public PermUserGroupAddCommand()`
- **method** `public PermUserGroupCommand()`
- **method** `public PermUserGroupListCommand()`
- **method** `public PermUserGroupRemoveCommand()`
- **ctor** `removeUserFromGroup(uuid, group)`
- **ctor** `super("group", "server.commands.perm.user.group.desc")`
- **ctor** `super("list", "server.commands.perm.user.group.list.desc")`
- **ctor** `super("add", "server.commands.perm.user.group.add.desc")`
- **ctor** `super("remove", "server.commands.perm.user.group.remove.desc")`

### class `PermUserGroupListCommand`

```java
static class PermUserGroupListCommand extends CommandBase /* */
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

### class `PermUserGroupAddCommand`

```java
static class PermUserGroupAddCommand extends CommandBase /* */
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

### class `PermUserGroupRemoveCommand`

```java
static class PermUserGroupRemoveCommand extends CommandBase /* */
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

