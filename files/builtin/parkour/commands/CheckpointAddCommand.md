# builtin/parkour/commands/CheckpointAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/parkour/commands/CheckpointAddCommand.java`

## Types

### class `CheckpointAddCommand`

```java
public class CheckpointAddCommand extends AbstractPlayerCommand
```

#### Fields

- `Int2ObjectMap<UUID> checkpointUUIDMap`
- `Holder<EntityStore> holder`
- `Integer index`
- `RequiredArg<Integer> indexArg`  
  _final_
- `Message MESSAGE_COMMANDS_CHECKPOINT_ADD_FAILED`  
  _final_
- `Message MESSAGE_COMMANDS_CHECKPOINT_ADD_SUCCESS`  
  _final_
- `Model model`
- `Vector3d position`
- `Vector3f rotation`
- `TransformComponent transform`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `public CheckpointAddCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getCheckpointUUIDMap()`
- **ctor** `getParkourCheckpointModel()`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `newHolder()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHECKPOINT_ADD_FAILED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CHECKPOINT_ADD_SUCCESS)`
- **ctor** `super("add", "server.commands.checkpoint.add.desc")`
- **method** `new TransformComponent(position, rotation)`
- **ctor** `translation("server.commands.checkpoint.add.failed")`
- **ctor** `translation("server.commands.checkpoint.add.success")`

