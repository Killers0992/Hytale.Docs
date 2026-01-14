# server/core/command/commands/player/effect/PlayerEffectClearCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/effect/PlayerEffectClearCommand.java`

## Types

### class `PlayerEffectClearCommand`

```java
public class PlayerEffectClearCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `EffectControllerComponent effectControllerComponent`
- `EffectControllerComponent effectControllerComponent`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_EFFECTS_CLEARED_OTHER`  
  _final_
- `Message MESSAGE_EFFECTS_CLEARED_SELF`  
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

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **method** `public PlayerEffectClearCommand()`
- **ctor** `PlayerEffectClearOtherCommand()`
- **ctor** `sendMessage(MESSAGE_EFFECTS_CLEARED_SELF)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("clear", "server.commands.player.effect.clear.desc")`
- **ctor** `super("server.commands.player.effect.clear.other.desc")`
- **ctor** `translation("server.commands.player.effect.clear.success.self")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.player.effect.clear.success.other")`

### class `PlayerEffectClearOtherCommand`

```java
static class PlayerEffectClearOtherCommand extends CommandBase /* */
```

#### Fields

- `EffectControllerComponent effectControllerComponent`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_EFFECTS_CLEARED_OTHER`  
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
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `PlayerEffectClearOtherCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("server.commands.player.effect.clear.other.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.player.effect.clear.success.other")`

