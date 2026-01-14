# server/core/permissions/commands/op/OpSelfCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/commands/op/OpSelfCommand.java`

## Types

### class `OpSelfCommand`

```java
public class OpSelfCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `return false`
- `Set<String> groups`
- `Message MESSAGE_COMMANDS_MULTIPLAYER_TIP`  
  _final_
- `Message MESSAGE_COMMANDS_NON_VANILLA_PERMISSIONS`  
  _final_
- `Message MESSAGE_COMMANDS_OP_ADDED`  
  _final_
- `Message MESSAGE_COMMANDS_OP_REMOVED`  
  _final_
- `Message MESSAGE_COMMANDS_SINGLEPLAYER_OWNER_REQ`  
  _final_
- `String opGroup`
- `PermissionsModule perms`
- `UUID uuid`

#### Methods / Constructors

- **ctor** `addUserToGroup(uuid, "OP")`
- **method** `boolean canGeneratePermission()`  
  _protected_
- **method** `void execute(@NonNullDecl CommandContext context, @NonNullDecl Store<EntityStore> store, @NonNullDecl Ref<EntityStore> ref, @NonNullDecl PlayerRef playerRef, @NonNullDecl World world)`  
  _protected_
- **ctor** `get()`
- **ctor** `getGroupsForUser(uuid)`
- **ctor** `getUuid()`
- **ctor** `if(!Constants.SINGLEPLAYER && !Constants.ALLOWS_SELF_OP_COMMAND)`
- **method** `public OpSelfCommand()`
- **ctor** `removeUserFromGroup(uuid, "OP")`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NON_VANILLA_PERMISSIONS)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SINGLEPLAYER_OWNER_REQ)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_OP_REMOVED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_OP_ADDED)`
- **ctor** `super("self", "server.commands.op.self.desc")`
- **ctor** `translation("server.commands.op.self.added")`
- **ctor** `translation("server.commands.op.self.removed")`
- **ctor** `translation("server.commands.op.self.nonVanillaPermissions")`
- **ctor** `translation("server.commands.op.self.singleplayerOwnerReq")`
- **ctor** `translation("server.commands.op.self.multiplayerTip")`

