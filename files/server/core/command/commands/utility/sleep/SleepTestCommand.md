# server/core/command/commands/utility/sleep/SleepTestCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/sleep/SleepTestCommand.java`

## Types

### class `SleepTestCommand`

```java
public class SleepTestCommand extends CommandBase /* */
```

#### Fields

- `long after`
- `long before`
- `int count`
- `< count`
- `DefaultArg<Integer> countArg`  
  _final_
- `long delta`
- `int i`
- `Message MESSAGE_COMMANDS_SLEEP_TEST_INTERRUPTED`  
  _final_
- `Metric metricDelta`
- `Metric metricOffset`
- `long offset`
- `int sleep`
- `DefaultArg<Integer> sleepArg`  
  _final_

#### Methods / Constructors

- **ctor** `add(delta)`
- **ctor** `add(offset)`
- **ctor** `catch(InterruptedException e)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(int i = 0; i < count; i++)`
- **ctor** `interrupt()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **method** `new Metric()`
- **method** `new Metric()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SLEEP_TEST_INTERRUPTED)`
- **ctor** `sleep(sleep)`
- **method** `public SleepTestCommand()`
- **ctor** `super("test", "server.commands.sleeptest.desc")`
- **ctor** `translation("server.commands.sleeptest.interrupted")`

