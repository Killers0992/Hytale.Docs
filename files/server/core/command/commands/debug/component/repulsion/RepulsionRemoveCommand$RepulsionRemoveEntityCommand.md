# server/core/command/commands/debug/component/repulsion/RepulsionRemoveCommand$RepulsionRemoveEntityCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/component/repulsion/RepulsionRemoveCommand$RepulsionRemoveEntityCommand.java`

## Types

### class `RepulsionRemoveEntityCommand`

```java
public class RepulsionRemoveEntityCommand extends AbstractWorldCommand /* */
```

#### Fields

- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `Message MESSAGE_COMMANDS_REPULSION_REMOVE_SUCCESS`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `public RepulsionRemoveEntityCommand()`
- **ctor** `sendMessage(RepulsionRemoveCommand.MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_REPULSION_REMOVE_SUCCESS)`
- **ctor** `super("entity", "server.commands.repulsion.remove.entity.desc")`
- **ctor** `translation("server.commands.repulsion.remove.success")`
- **ctor** `withRequiredArg("entity", "server.commands.repulsion.remove.entity.desc", ArgTypes.ENTITY_ID)`

