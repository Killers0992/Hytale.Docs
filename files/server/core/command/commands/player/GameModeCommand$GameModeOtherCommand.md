# server/core/command/commands/player/GameModeCommand$GameModeOtherCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/GameModeCommand$GameModeOtherCommand.java`

## Types

### class `GameModeOtherCommand`

```java
class GameModeOtherCommand extends CommandBase /* */
```

#### Fields

- `GameMode gameMode`
- `RequiredArg<GameMode> gameModeArg`  
  _final_
- `Message gameModeMessage`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `World world`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `GameModeOtherCommand()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("server.commands.gamemode.other.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`

