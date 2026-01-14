# builtin/parkour/commands/CheckpointResetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/parkour/commands/CheckpointResetCommand.java`

## Types

### class `CheckpointResetCommand`

```java
public class CheckpointResetCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_CHECKPOINT_RESET_SUCCESS`  
  _final_
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **method** `public CheckpointResetCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHECKPOINT_RESET_SUCCESS)`
- **ctor** `super("reset", "server.commands.checkpoint.reset.desc")`
- **ctor** `translation("server.commands.checkpoint.reset.success")`

