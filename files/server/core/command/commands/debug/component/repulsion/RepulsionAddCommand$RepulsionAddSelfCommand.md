# server/core/command/commands/debug/component/repulsion/RepulsionAddCommand$RepulsionAddSelfCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/component/repulsion/RepulsionAddCommand$RepulsionAddSelfCommand.java`

## Types

### class `RepulsionAddSelfCommand`

```java
public class RepulsionAddSelfCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_REPULSION_ADD_ALREADY_ADDED`  
  _final_
- `Message MESSAGE_COMMANDS_REPULSION_ADD_SUCCESS`  
  _final_
- `RepulsionConfig repulsionConfig`
- `RequiredArg<RepulsionConfig> repulsionConfigArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **method** `public RepulsionAddSelfCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_REPULSION_ADD_ALREADY_ADDED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_REPULSION_ADD_SUCCESS)`
- **ctor** `super("self", "server.commands.repulsion.add.self.desc")`
- **ctor** `translation("server.commands.repulsion.add.alreadyAdded")`
- **ctor** `translation("server.commands.repulsion.add.success")`

