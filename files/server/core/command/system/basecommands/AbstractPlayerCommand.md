# server/core/command/system/basecommands/AbstractPlayerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/basecommands/AbstractPlayerCommand.java`

## Types

### class `AbstractPlayerCommand`

```java
abstract class AbstractPlayerCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_OR_ARG`  
  _final_
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `World world`

#### Methods / Constructors

- **method** `public AbstractPlayerCommand(@Nonnull String name, @Nonnull String description)`
- **method** `public AbstractPlayerCommand(@Nonnull String name, @Nonnull String description, boolean requiresConfirmation)`
- **method** `public AbstractPlayerCommand(@Nonnull String description)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `execute(context, store, ref, playerRefComponent, world)`
- **method** `void execute(@Nonnull CommandContext paramCommandContext, @Nonnull Store<EntityStore> paramStore, @Nonnull Ref<EntityStore> paramRef, @Nonnull PlayerRef paramPlayerRef, @Nonnull World paramWorld)`  
  _abstract_
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _final_
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(ref == null)`
- **ctor** `if(playerRefComponent == null)`
- **ctor** `param("option", "player")`
- **ctor** `senderAsPlayerRef()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_OR_ARG)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super(name, description)`
- **ctor** `super(name, description, requiresConfirmation)`
- **ctor** `super(description)`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`

