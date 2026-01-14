# server/core/command/system/basecommands/AbstractAsyncCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/basecommands/AbstractAsyncCommand.java`

## Types

### class `AbstractAsyncCommand`

```java
abstract class AbstractAsyncCommand extends AbstractCommand /* */
```

#### Fields

- `Message MESSAGE_MODULES_COMMAND_RUNTIME_ERROR`  
  _final_

#### Methods / Constructors

- **method** `public AbstractAsyncCommand(@Nonnull String name, @Nonnull String description)`
- **method** `public AbstractAsyncCommand(@Nonnull String name, @Nonnull String description, boolean requiresConfirmation)`
- **method** `public AbstractAsyncCommand(@Nonnull String description)`
- **ctor** `catch(Exception e)`
- **ctor** `color(Color.RED)`
- **method** `CompletableFuture<Void> execute(@Nonnull CommandContext context)`  
  _final_
- **method** `return executeAsync(context)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext paramCommandContext)`  
  _abstract_
- **ctor** `log("Exception while running that command:")`
- **ctor** `run()`
- **method** `CompletableFuture<Void> runAsync(@Nonnull CommandContext context, @Nonnull Runnable runnable, @Nonnull Executor executor)`  
  _public_
- **ctor** `sendMessage(MESSAGE_MODULES_COMMAND_RUNTIME_ERROR)`
- **ctor** `super(name, description)`
- **ctor** `super(name, description, requiresConfirmation)`
- **ctor** `super(description)`

