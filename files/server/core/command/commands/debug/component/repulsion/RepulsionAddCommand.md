# server/core/command/commands/debug/component/repulsion/RepulsionAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/component/repulsion/RepulsionAddCommand.java`

## Types

### class `RepulsionAddCommand`

```java
public class RepulsionAddCommand extends AbstractCommandCollection /* */
```

#### Fields

- `Message COMMANDS_REPULSION_ADD_SUCCESS`  
  _final_
- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `Message MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_REPULSION_ADD_ALREADY_ADDED`  
  _final_
- `Message MESSAGE_COMMANDS_REPULSION_ADD_ALREADY_ADDED`  
  _final_
- `Message MESSAGE_COMMANDS_REPULSION_ADD_SUCCESS`  
  _final_
- `RepulsionConfig repulsionConfig`
- `RepulsionConfig repulsionConfig`
- `RequiredArg<RepulsionConfig> repulsionConfigArg`  
  _final_
- `RequiredArg<RepulsionConfig> repulsionConfigArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **method** `public RepulsionAddCommand()`
- **method** `public RepulsionAddEntityCommand()`
- **method** `public RepulsionAddSelfCommand()`
- **ctor** `sendMessage(RepulsionAddCommand.MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_REPULSION_ADD_ALREADY_ADDED)`
- **ctor** `sendMessage(COMMANDS_REPULSION_ADD_SUCCESS)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_REPULSION_ADD_ALREADY_ADDED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_REPULSION_ADD_SUCCESS)`
- **ctor** `super("add", "server.commands.repulsion.add.desc")`
- **ctor** `super("entity", "server.commands.repulsion.add.entity.desc")`
- **ctor** `super("self", "server.commands.repulsion.add.self.desc")`
- **ctor** `translation("server.commands.errors.targetNotInWorld")`
- **ctor** `translation("server.commands.repulsion.add.alreadyAdded")`
- **ctor** `translation("server.commands.repulsion.add.success")`
- **ctor** `translation("server.commands.repulsion.add.alreadyAdded")`
- **ctor** `translation("server.commands.repulsion.add.success")`
- **ctor** `withRequiredArg("entity", "server.commands.repulsion.add.entity.desc", ArgTypes.ENTITY_ID)`

### class `RepulsionAddEntityCommand`

```java
static class RepulsionAddEntityCommand extends AbstractWorldCommand /* */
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

### class `RepulsionAddSelfCommand`

```java
static class RepulsionAddSelfCommand extends AbstractTargetPlayerCommand /* */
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

