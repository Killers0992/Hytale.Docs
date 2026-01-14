# server/core/command/system/basecommands/AbstractAsyncPlayerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/basecommands/AbstractAsyncPlayerCommand.java`

## Types

### class `AbstractAsyncPlayerCommand`

```java
abstract class AbstractAsyncPlayerCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_OR_ARG`  
  _final_
- `return null`
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `World world`

#### Methods / Constructors

- **method** `public AbstractAsyncPlayerCommand(@Nonnull String name, @Nonnull String description)`
- **method** `public AbstractAsyncPlayerCommand(@Nonnull String name, @Nonnull String description, boolean requiresConfirmation)`
- **method** `public AbstractAsyncPlayerCommand(@Nonnull String description)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _final_
- **method** `return executeAsync(context, store, ref, playerRefComponent, world)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext paramCommandContext, @Nonnull Store<EntityStore> paramStore, @Nonnull Ref<EntityStore> paramRef, @Nonnull PlayerRef paramPlayerRef, @Nonnull World paramWorld)`  
  _abstract_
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

