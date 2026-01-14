# server/core/command/commands/player/WhoAmICommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/WhoAmICommand.java`

## Types

### class `WhoAmICommand`

```java
public class WhoAmICommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Message message`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `String UUID_ALIAS`  
  _final_
- `World world`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "uuid" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `sendMessage(message)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendPlayerInfo(context, playerRef)`
- **method** `void sendPlayerInfo(@Nonnull CommandContext context, @Nonnull PlayerRef playerRef)`  
  _static_
- **ctor** `sendPlayerInfo(context, playerRef)`
- **ctor** `setPermissionGroup(GameMode.Adventure)`
- **ctor** `super("whoami", "server.commands.whoami.desc")`
- **ctor** `super("server.commands.whoami.other.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **method** `public WhoAmICommand()`
- **ctor** `WhoAmIOtherCommand()`

### class `WhoAmIOtherCommand`

```java
static class WhoAmIOtherCommand extends CommandBase /* */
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
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendPlayerInfo(context, playerRef)`
- **ctor** `super("server.commands.whoami.other.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `WhoAmIOtherCommand()`

