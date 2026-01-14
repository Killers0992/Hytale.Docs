# server/core/command/commands/debug/stresstest/StressTestStopCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/stresstest/StressTestStopCommand.java`

## Types

### class `StressTestStopCommand`

```java
public class StressTestStopCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_STRESS_TEST_NOT_STARTED`  
  _final_
- `Message MESSAGE_COMMANDS_STRESS_TEST_STOPPED`  
  _final_

#### Methods / Constructors

- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_COMMANDS_STRESS_TEST_NOT_STARTED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_STRESS_TEST_STOPPED)`
- **ctor** `stop()`
- **method** `public StressTestStopCommand()`
- **ctor** `super("stop", "server.commands.stresstest.stop.desc")`
- **ctor** `translation("server.commands.stresstest.notStarted")`
- **ctor** `translation("server.commands.stresstest.stopped")`

