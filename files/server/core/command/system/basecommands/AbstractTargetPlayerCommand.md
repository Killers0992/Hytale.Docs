# server/core/command/system/basecommands/AbstractTargetPlayerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/basecommands/AbstractTargetPlayerCommand.java`

## Types

### class `AbstractTargetPlayerCommand`

```java
abstract class AbstractTargetPlayerCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `OptionalArg<PlayerRef> playerArg`  
  _final_
- `PlayerRef playerRefComponent`
- `Store<EntityStore> targetStore`
- `World targetWorld`

#### Methods / Constructors

- **method** `public AbstractTargetPlayerCommand(@Nonnull String name, @Nonnull String description)`
- **method** `public AbstractTargetPlayerCommand(@Nonnull String name, @Nonnull String description, boolean requiresConfirmation)`
- **method** `public AbstractTargetPlayerCommand(@Nonnull String description)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `execute(context, sourceRef, targetRef, playerRefComponent, targetWorld, targetStore)`
- **method** `void execute(@Nonnull CommandContext paramCommandContext, @Nullable Ref<EntityStore> paramRef1, @Nonnull Ref<EntityStore> paramRef2, @Nonnull PlayerRef paramPlayerRef, @Nonnull World paramWorld, @Nonnull Store<EntityStore> paramStore)`  
  _abstract_
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _final_
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super(name, description)`
- **ctor** `super(name, description, requiresConfirmation)`
- **ctor** `super(description)`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`

