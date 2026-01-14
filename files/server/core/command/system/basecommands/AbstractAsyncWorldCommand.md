# server/core/command/system/basecommands/AbstractAsyncWorldCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/basecommands/AbstractAsyncWorldCommand.java`

## Types

### class `AbstractAsyncWorldCommand`

```java
abstract class AbstractAsyncWorldCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_ERRORS_NO_WORLD`  
  _final_
- `World world`
- `OptionalArg<World> worldArg`  
  _final_

#### Methods / Constructors

- **method** `public AbstractAsyncWorldCommand(@Nonnull String name, @Nonnull String description)`
- **method** `public AbstractAsyncWorldCommand(@Nonnull String name, @Nonnull String description, boolean requiresConfirmation)`
- **method** `public AbstractAsyncWorldCommand(@Nonnull String description)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _final_
- **method** `return executeAsync(context, world)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext paramCommandContext, @Nonnull World paramWorld)`  
  _abstract_
- **ctor** `getProcessed(context)`
- **ctor** `if(world == null)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_NO_WORLD)`
- **ctor** `super(name, description)`
- **ctor** `super(name, description, requiresConfirmation)`
- **ctor** `super(description)`
- **ctor** `translation("server.commands.errors.noWorld")`

