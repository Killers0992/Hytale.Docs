# server/core/permissions/commands/PermUserCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/PermUserCommand.java`

## Types

### class `PermUserCommand`

```java
public class PermUserCommand extends AbstractCommandCollection /* */
```

#### Fields

- `String group`
- `String group`
- `String group`
- `String group`
- `RequiredArg<String> groupArg`  
  _final_
- `RequiredArg<String> groupArg`  
  _final_
- `RequiredArg<String> groupArg`  
  _final_
- `RequiredArg<String> groupArg`  
  _final_
- `Set<Message> groups`
- `Set<Message> groups`
- `Message header`
- `Message header`
- `Message header`
- `HashSet<String> permissions`
- `HashSet<String> permissions`
- `RequiredArg<List<String>> permissionsArg`  
  _final_
- `RequiredArg<List<String>> permissionsArg`  
  _final_
- `Set<Message> userPermissions`
- `UUID uuid`
- `UUID uuid`
- `UUID uuid`
- `UUID uuid`
- `UUID uuid`
- `UUID uuid`
- `UUID uuid`
- `UUID uuid`
- `UUID uuid`
- `RequiredArg<UUID> uuidArg`  
  _final_
- `RequiredArg<UUID> uuidArg`  
  _final_
- `RequiredArg<UUID> uuidArg`  
  _final_
- `RequiredArg<UUID> uuidArg`  
  _final_
- `RequiredArg<UUID> uuidArg`  
  _final_
- `RequiredArg<UUID> uuidArg`  
  _final_
- `RequiredArg<UUID> uuidArg`  
  _final_
- `RequiredArg<UUID> uuidArg`  
  _final_
- `RequiredArg<UUID> uuidArg`  
  _final_

#### Methods / Constructors

- **ctor** `addUserPermission(uuid, permissions)`
- **ctor** `addUserToGroup(uuid, group)`
- **ctor** `addUserToGroup(uuid, group)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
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
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **method** `public PermUserAddCommand()`
- **method** `public PermUserCommand()`
- **method** `public PermUserGroupAddCommand()`
- **method** `public PermUserGroupAddCommand()`
- **method** `public PermUserGroupCommand()`
- **method** `public PermUserGroupListCommand()`
- **method** `public PermUserGroupListCommand()`
- **method** `public PermUserGroupRemoveCommand()`
- **method** `public PermUserGroupRemoveCommand()`
- **method** `public PermUserListCommand()`
- **method** `public PermUserRemoveCommand()`
- **ctor** `removeUserFromGroup(uuid, group)`
- **ctor** `removeUserFromGroup(uuid, group)`
- **ctor** `removeUserPermission(uuid, permissions)`
- **ctor** `super("user", "server.commands.perm.user.desc")`
- **ctor** `super("list", "server.commands.perm.user.list.desc")`
- **ctor** `super("add", "server.commands.perm.user.add.desc")`
- **ctor** `super("remove", "server.commands.perm.user.remove.desc")`
- **ctor** `super("group", "server.commands.perm.user.group.desc")`
- **ctor** `super("list", "server.commands.perm.user.group.list.desc")`
- **ctor** `super("add", "server.commands.perm.user.group.add.desc")`
- **ctor** `super("remove", "server.commands.perm.user.group.remove.desc")`
- **ctor** `super("list", "server.commands.perm.user.group.list.desc")`
- **ctor** `super("add", "server.commands.perm.user.group.add.desc")`
- **ctor** `super("remove", "server.commands.perm.user.group.remove.desc")`

### class `PermUserListCommand`

```java
static class PermUserListCommand extends CommandBase /* */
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

### class `PermUserAddCommand`

```java
static class PermUserAddCommand extends CommandBase /* */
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

### class `PermUserRemoveCommand`

```java
static class PermUserRemoveCommand extends CommandBase /* */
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

### class `PermUserGroupCommand`

```java
static class PermUserGroupCommand extends AbstractCommandCollection /* */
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

- **ctor** `get(context)`
- **ctor** `get(context)`
- **method** `public PermUserGroupRemoveCommand()`
- **ctor** `removeUserFromGroup(uuid, group)`
- **ctor** `super("remove", "server.commands.perm.user.group.remove.desc")`

### class `PermUserGroupListCommand`

```java
static class PermUserGroupListCommand extends CommandBase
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
static class PermUserGroupAddCommand extends CommandBase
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
static class PermUserGroupRemoveCommand extends CommandBase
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

