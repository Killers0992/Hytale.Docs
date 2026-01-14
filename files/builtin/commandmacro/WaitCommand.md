# builtin/commandmacro/WaitCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/commandmacro/WaitCommand.java`

## Types

### class `WaitCommand`

```java
public class WaitCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `Runnable EMPTY_RUNNABLE`  
  _final_
- `long MILLISECONDS_TO_SECONDS_MULTIPLIER`  
  _final_
- `FlagArg printArg`  
  _final_
- `Runnable runnable`
- `CommandSender sender`
- `RequiredArg<Float> timeArg`  
  _final_

#### Methods / Constructors

- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `sender()`
- **ctor** `super("wait", "server.commands.wait.desc")`
- **method** `public WaitCommand()`
- **ctor** `withFlagArg("print", "server.commands.wait.arg.print")`

