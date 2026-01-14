# server/core/command/commands/utility/help/HelpCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/help/HelpCommand.java`

## Types

### class `HelpCommand`

```java
public class HelpCommand extends AbstractAsyncCommand
```

#### Fields

- `Set<String> aliases`
- `RequiredArg<String> commandArg`  
  _final_
- `String commandName`
- `AbstractCommand> commands`
- `String lowerName`
- `return lowerName`
- `return lowerName`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `return null`
- `Player playerComponent`
- `Ref<EntityStore> playerRef`
- `PlayerRef playerRefComponent`
- `String resolvedCommand`
- `Store<EntityStore> store`
- `World world`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "?" })`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getAliases()`
- **ctor** `getCommandRegistration()`
- **ctor** `getKey()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **method** `public HelpCommand()`
- **ctor** `HelpCommandVariant()`
- **ctor** `if(commandNameOrAlias == null)`
- **method** `CompletableFuture<Void> openHelpUI(@Nonnull CommandContext context, @Nullable String initialCommand)`  
  _static_
- **ctor** `openHelpUI(context, commandName)`
- **ctor** `resolveCommandName(initialCommand)`
- **method** `String resolveCommandName(@Nullable String commandNameOrAlias)`  
  _static_
- **ctor** `senderAsPlayerRef()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `setPermissionGroup(GameMode.Adventure)`
- **ctor** `super("help", "server.commands.help.desc")`
- **ctor** `super("server.commands.help.command.desc")`
- **ctor** `toLowerCase()`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`

### class `HelpCommandVariant`

```java
static class HelpCommandVariant extends AbstractAsyncCommand /* */
```

#### Fields

- `RequiredArg<String> commandArg`  
  _final_
- `String commandName`

#### Methods / Constructors

- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `HelpCommandVariant()`
- **ctor** `openHelpUI(context, commandName)`
- **ctor** `super("server.commands.help.command.desc")`

