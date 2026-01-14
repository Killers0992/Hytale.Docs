# server/core/command/system/basecommands/AbstractWorldCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/basecommands/AbstractWorldCommand.java`

## Types

### class `AbstractWorldCommand`

```java
abstract class AbstractWorldCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_ERRORS_NO_WORLD`  
  _final_
- `Store<EntityStore> store`
- `World world`
- `OptionalArg<World> worldArg`  
  _final_

#### Methods / Constructors

- **method** `public AbstractWorldCommand(@Nonnull String name, @Nonnull String description)`
- **method** `public AbstractWorldCommand(@Nonnull String name, @Nonnull String description, boolean requiresConfirmation)`
- **method** `public AbstractWorldCommand(@Nonnull String description)`
- **ctor** `completedFuture(null)`
- **method** `void execute(@Nonnull CommandContext paramCommandContext, @Nonnull World paramWorld, @Nonnull Store<EntityStore> paramStore)`  
  _abstract_
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _final_
- **ctor** `getProcessed(context)`
- **ctor** `getStore()`
- **ctor** `if(world == null)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_NO_WORLD)`
- **ctor** `super(name, description)`
- **ctor** `super(name, description, requiresConfirmation)`
- **ctor** `super(description)`
- **ctor** `translation("server.commands.errors.noWorld")`

