# server/core/command/commands/debug/component/repulsion/RepulsionRemoveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/component/repulsion/RepulsionRemoveCommand.java`

## Types

### class `RepulsionRemoveCommand`

```java
public class RepulsionRemoveCommand extends AbstractCommandCollection /* */
```

#### Fields

- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `Message MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_REPULSION_REMOVE_SUCCESS`  
  _final_
- `Message MESSAGE_COMMANDS_REPULSION_REMOVE_SUCCESS`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `public RepulsionRemoveCommand()`
- **method** `public RepulsionRemoveEntityCommand()`
- **method** `public RepulsionRemoveSelfCommand()`
- **ctor** `sendMessage(RepulsionRemoveCommand.MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_REPULSION_REMOVE_SUCCESS)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_REPULSION_REMOVE_SUCCESS)`
- **ctor** `super("remove", "server.commands.repulsion.remove.desc")`
- **ctor** `super("entity", "server.commands.repulsion.remove.entity.desc")`
- **ctor** `super("self", "server.commands.repulsion.remove.self.desc")`
- **ctor** `translation("server.commands.errors.targetNotInWorld")`
- **ctor** `translation("server.commands.repulsion.remove.success")`
- **ctor** `translation("server.commands.repulsion.remove.success")`
- **ctor** `withRequiredArg("entity", "server.commands.repulsion.remove.entity.desc", ArgTypes.ENTITY_ID)`

### class `RepulsionRemoveEntityCommand`

```java
static class RepulsionRemoveEntityCommand extends AbstractWorldCommand /* */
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

### class `RepulsionRemoveSelfCommand`

```java
static class RepulsionRemoveSelfCommand extends AbstractTargetPlayerCommand /* */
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

