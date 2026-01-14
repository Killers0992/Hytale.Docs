# server/core/command/commands/debug/component/repulsion/RepulsionRemoveCommand$RepulsionRemoveSelfCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/component/repulsion/RepulsionRemoveCommand$RepulsionRemoveSelfCommand.java`

## Types

### class `RepulsionRemoveSelfCommand`

```java
public class RepulsionRemoveSelfCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_REPULSION_REMOVE_SUCCESS`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `public RepulsionRemoveSelfCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_REPULSION_REMOVE_SUCCESS)`
- **ctor** `super("self", "server.commands.repulsion.remove.self.desc")`
- **ctor** `translation("server.commands.repulsion.remove.success")`

