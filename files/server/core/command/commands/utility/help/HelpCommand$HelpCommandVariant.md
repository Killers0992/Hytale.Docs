# server/core/command/commands/utility/help/HelpCommand$HelpCommandVariant.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/help/HelpCommand$HelpCommandVariant.java`

## Types

### class `HelpCommandVariant`

```java
class HelpCommandVariant extends AbstractAsyncCommand /* */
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

