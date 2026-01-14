# builtin/instances/command/InstanceExitCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/command/InstanceExitCommand.java`

## Types

### class `InstanceExitCommand`

```java
public class InstanceExitCommand extends AbstractPlayerCommand
```

#### Fields

- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_INSTANCES_EXIT_FAIL`  
  _final_
- `Message MESSAGE_COMMANDS_INSTANCES_EXIT_FAIL`  
  _final_
- `Message MESSAGE_COMMANDS_INSTANCES_EXIT_SUCCESS_SELF`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `World world`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "leave" })`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `catch(IllegalArgumentException e)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **method** `public InstanceExitCommand()`
- **ctor** `InstanceExitOtherCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_INSTANCES_EXIT_SUCCESS_SELF)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_INSTANCES_EXIT_FAIL)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_INSTANCES_EXIT_FAIL)`
- **ctor** `super("exit", "server.commands.instances.exit.desc")`
- **ctor** `super("server.commands.instances.exit.other.desc")`
- **ctor** `translation("server.commands.instances.exit.fail")`
- **ctor** `translation("server.commands.instances.exit.success.self")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.instances.exit.fail")`

### class `InstanceExitOtherCommand`

```java
static class InstanceExitOtherCommand extends CommandBase /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_INSTANCES_EXIT_FAIL`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `World world`

#### Methods / Constructors

- **ctor** `catch(IllegalArgumentException e)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `InstanceExitOtherCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_INSTANCES_EXIT_FAIL)`
- **ctor** `super("server.commands.instances.exit.other.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.instances.exit.fail")`

