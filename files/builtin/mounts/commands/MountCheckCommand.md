# builtin/mounts/commands/MountCheckCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/commands/MountCheckCommand.java`

## Types

### class `MountCheckCommand`

```java
public class MountCheckCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_CHECK_MOUNTED_TO_BLOCK`  
  _final_
- `Message MESSAGE_COMMANDS_CHECK_MOUNTED_TO_ENTITY`  
  _final_
- `Message MESSAGE_COMMANDS_CHECK_NO_COMPONENT`  
  _final_
- `Message MESSAGE_COMMANDS_CHECK_UNKNOWN_STATUS`  
  _final_
- `MountedComponent mountedComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `if(mountedComponent == null)`
- **method** `public MountCheckCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHECK_NO_COMPONENT)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHECK_MOUNTED_TO_ENTITY)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHECK_MOUNTED_TO_BLOCK)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHECK_UNKNOWN_STATUS)`
- **ctor** `super("check", "server.commands.check.desc")`
- **ctor** `translation("server.commands.check.noComponent")`
- **ctor** `translation("server.commands.check.mountedToEntity")`
- **ctor** `translation("server.commands.check.mountedToBlock")`
- **ctor** `translation("server.commands.check.unknownStatus")`

