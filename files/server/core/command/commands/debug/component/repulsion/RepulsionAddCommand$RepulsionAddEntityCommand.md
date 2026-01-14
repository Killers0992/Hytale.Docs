# server/core/command/commands/debug/component/repulsion/RepulsionAddCommand$RepulsionAddEntityCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/component/repulsion/RepulsionAddCommand$RepulsionAddEntityCommand.java`

## Types

### class `RepulsionAddEntityCommand`

```java
public class RepulsionAddEntityCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Message COMMANDS_REPULSION_ADD_SUCCESS`  
  _final_
- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `Message MESSAGE_COMMANDS_REPULSION_ADD_ALREADY_ADDED`  
  _final_
- `RepulsionConfig repulsionConfig`
- `RequiredArg<RepulsionConfig> repulsionConfigArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **method** `public RepulsionAddEntityCommand()`
- **ctor** `sendMessage(RepulsionAddCommand.MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_REPULSION_ADD_ALREADY_ADDED)`
- **ctor** `sendMessage(COMMANDS_REPULSION_ADD_SUCCESS)`
- **ctor** `super("entity", "server.commands.repulsion.add.entity.desc")`
- **ctor** `translation("server.commands.repulsion.add.alreadyAdded")`
- **ctor** `translation("server.commands.repulsion.add.success")`
- **ctor** `withRequiredArg("entity", "server.commands.repulsion.add.entity.desc", ArgTypes.ENTITY_ID)`

