# server/core/command/commands/player/effect/PlayerEffectApplyCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/effect/PlayerEffectApplyCommand.java`

## Types

### class `PlayerEffectApplyCommand`

```java
public class PlayerEffectApplyCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `float DEFAULT_DURATION`  
  _final_
- `Float duration`
- `Float duration`
- `DefaultArg<Float> durationArg`  
  _final_
- `DefaultArg<Float> durationArg`  
  _final_
- `EntityEffect effect`
- `EntityEffect effect`
- `RequiredArg<EntityEffect> effectArg`  
  _final_
- `RequiredArg<EntityEffect> effectArg`  
  _final_
- `EffectControllerComponent effectControllerComponent`
- `EffectControllerComponent effectControllerComponent`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_EFFECT_APPLIED_OTHER`  
  _final_
- `Message MESSAGE_EFFECT_APPLIED_SELF`  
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
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **method** `public PlayerEffectApplyCommand()`
- **ctor** `PlayerEffectApplyOtherCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("apply", "server.commands.player.effect.apply.desc")`
- **ctor** `super("server.commands.player.effect.apply.other.desc")`
- **ctor** `translation("server.commands.player.effect.apply.success.self")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.player.effect.apply.success.other")`

### class `PlayerEffectApplyOtherCommand`

```java
static class PlayerEffectApplyOtherCommand extends CommandBase /* */
```

#### Fields

- `Float duration`
- `DefaultArg<Float> durationArg`  
  _final_
- `EntityEffect effect`
- `RequiredArg<EntityEffect> effectArg`  
  _final_
- `EffectControllerComponent effectControllerComponent`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_EFFECT_APPLIED_OTHER`  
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
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `PlayerEffectApplyOtherCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("server.commands.player.effect.apply.other.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.player.effect.apply.success.other")`

