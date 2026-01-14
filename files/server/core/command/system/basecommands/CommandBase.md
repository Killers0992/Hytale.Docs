# server/core/command/system/basecommands/CommandBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/basecommands/CommandBase.java`

## Types

### class `CommandBase`

```java
abstract class CommandBase extends AbstractCommand /* */
```

#### Fields

- `return null`

#### Methods / Constructors

- **method** `public CommandBase(@Nonnull String name, @Nonnull String description)`
- **method** `public CommandBase(@Nonnull String name, @Nonnull String description, boolean requiresConfirmation)`
- **method** `public CommandBase(@Nonnull String description)`
- **method** `CompletableFuture<Void> execute(@Nonnull CommandContext context)`  
  _final_
- **ctor** `executeSync(context)`
- **method** `void executeSync(@Nonnull CommandContext paramCommandContext)`  
  _abstract_
- **ctor** `super(name, description)`
- **ctor** `super(name, description, requiresConfirmation)`
- **ctor** `super(description)`

