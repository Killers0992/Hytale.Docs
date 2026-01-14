# server/core/command/commands/player/SudoCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/SudoCommand.java`

## Types

### class `SudoCommand`

```java
public class SudoCommand extends CommandBase
```

#### Fields

- `int commandIndex`
- `String commandToExecute`
- `String finalCommand`
- `String inputString`
- `Message MESSAGE_COMMANDS_SU_INVALID_USAGE`  
  _final_
- `ObjectArrayList<PlayerRef> objectArrayList`
- `PlayerRef player`
- `RequiredArg<String> playerArg`  
  _final_
- `Player playerComponent`
- `String playerName`
- `List<PlayerRef> players`
- `String rawArgs`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `World world`

#### Methods / Constructors

- **ctor** `add(player)`
- **ctor** `addAliases(new String[] { "su" })`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(PlayerRef player : objectArrayList)`
- **ctor** `get(context)`
- **ctor** `getInputString()`
- **ctor** `getPlayer(playerName, NameMatching.DEFAULT)`
- **ctor** `getPlayers()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(commandIndex == -1)`
- **ctor** `if(player == null)`
- **ctor** `indexOf(' ')`
- **method** `new ObjectArrayList()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SU_INVALID_USAGE)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SU_INVALID_USAGE)`
- **ctor** `setAllowsExtraArguments(true)`
- **ctor** `stripCommandName(inputString)`
- **ctor** `substring(1)`
- **method** `public SudoCommand()`
- **ctor** `super("sudo", "server.commands.sudo.desc")`
- **ctor** `translation("server.commands.sudo.invalidusage")`
- **ctor** `trim()`

