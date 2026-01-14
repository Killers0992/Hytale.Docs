# server/core/command/commands/player/GameModeCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/GameModeCommand.java`

## Types

### class `GameModeCommand`

```java
public class GameModeCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `GameMode gameMode`
- `GameMode gameMode`
- `RequiredArg<GameMode> gameModeArg`  
  _final_
- `RequiredArg<GameMode> gameModeArg`  
  _final_
- `Message gameModeMessage`
- `Message gameModeMessage`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_GAMEMODE_ALREADY_IN_MODE_SELF`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `World world`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "gm" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `public GameModeCommand()`
- **ctor** `GameModeOtherCommand()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_GAMEMODE_ALREADY_IN_MODE_SELF)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("gamemode", "server.commands.gamemode.desc")`
- **ctor** `super("server.commands.gamemode.other.desc")`
- **ctor** `translation("server.commands.gamemode.alreadyInMode.self")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`

### class `GameModeOtherCommand`

```java
static class GameModeOtherCommand extends CommandBase /* */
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

