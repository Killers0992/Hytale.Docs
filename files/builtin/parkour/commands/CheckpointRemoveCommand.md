# builtin/parkour/commands/CheckpointRemoveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/parkour/commands/CheckpointRemoveCommand.java`

## Types

### class `CheckpointRemoveCommand`

```java
public class CheckpointRemoveCommand extends AbstractWorldCommand
```

#### Fields

- `Int2ObjectMap<UUID> checkpointUUIDMap`
- `int index`
- `RequiredArg<Integer> indexArg`  
  _final_
- `Message MESSAGE_COMMANDS_CHECKPOINT_REMOVE_FAILED`  
  _final_
- `Message MESSAGE_COMMANDS_CHECKPOINT_REMOVE_SUCCESS`  
  _final_
- `Ref<EntityStore> ref`
- `UUID uuid`

#### Methods / Constructors

- **method** `public CheckpointRemoveCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(index)`
- **ctor** `getCheckpointUUIDMap()`
- **ctor** `getRefFromUUID(uuid)`
- **ctor** `if(uuid == null)`
- **ctor** `intValue()`
- **ctor** `remove(index)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHECKPOINT_REMOVE_FAILED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHECKPOINT_REMOVE_FAILED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHECKPOINT_REMOVE_SUCCESS)`
- **ctor** `super("remove", "server.commands.checkpoint.remove.desc")`
- **ctor** `translation("server.commands.checkpoint.remove.failed")`
- **ctor** `translation("server.commands.checkpoint.remove.success")`
- **ctor** `updateLastIndex()`

