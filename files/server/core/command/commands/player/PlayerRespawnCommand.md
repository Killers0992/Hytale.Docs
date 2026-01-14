# server/core/command/commands/player/PlayerRespawnCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/PlayerRespawnCommand.java`

## Types

### class `PlayerRespawnCommand`

```java
public class PlayerRespawnCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_PLAYER_RESPAWN_SUCCESS_SELF`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `World world`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **method** `public PlayerRespawnCommand()`
- **ctor** `PlayerRespawnOtherCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_PLAYER_RESPAWN_SUCCESS_SELF)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("respawn", "server.commands.player.respawn.desc")`
- **ctor** `super("server.commands.player.respawn.other.desc")`
- **ctor** `translation("server.commands.player.respawn.success.self")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`

### class `PlayerRespawnOtherCommand`

```java
static class PlayerRespawnOtherCommand extends CommandBase /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `World world`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `PlayerRespawnOtherCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("server.commands.player.respawn.other.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`

