# server/core/command/commands/player/DamageCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/DamageCommand.java`

## Types

### class `DamageCommand`

```java
public class DamageCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `double amount`
- `double amount`
- `OptionalArg<Double> amountArg`  
  _final_
- `OptionalArg<Double> amountArg`  
  _final_
- `Damage damage`
- `Damage damage`
- `String damageFmt`
- `String damageFmt`
- `Damage.CommandSource damageSource`
- `Damage.CommandSource damageSource`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`
- `boolean silent`
- `boolean silent`
- `FlagArg silentArg`  
  _final_
- `FlagArg silentArg`  
  _final_
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `World world`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "hurt" })`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **method** `public DamageCommand()`
- **ctor** `DamageOtherCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(silent)`
- **ctor** `if(playerComponent == null)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("damage", "server.commands.damage.desc")`
- **ctor** `super("server.commands.damage.other.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `withFlagArg("silent", "server.commands.damage.arg.silent.desc")`
- **ctor** `withFlagArg("silent", "server.commands.damage.arg.silent.desc")`

### class `DamageOtherCommand`

```java
static class DamageOtherCommand extends CommandBase /* */
```

#### Fields

- `double amount`
- `OptionalArg<Double> amountArg`  
  _final_
- `Damage damage`
- `String damageFmt`
- `Damage.CommandSource damageSource`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`
- `boolean silent`
- `FlagArg silentArg`  
  _final_
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `World world`

#### Methods / Constructors

- **ctor** `booleanValue()`
- **ctor** `DamageOtherCommand()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("server.commands.damage.other.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `withFlagArg("silent", "server.commands.damage.arg.silent.desc")`

