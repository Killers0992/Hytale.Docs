# builtin/instances/command/InstanceExitCommand$InstanceExitOtherCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/command/InstanceExitCommand$InstanceExitOtherCommand.java`

## Types

### class `InstanceExitOtherCommand`

```java
class InstanceExitOtherCommand extends CommandBase /* */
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

