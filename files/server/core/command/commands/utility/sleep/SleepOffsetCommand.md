# server/core/command/commands/utility/sleep/SleepOffsetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/sleep/SleepOffsetCommand.java`

## Types

### class `SleepOffsetCommand`

```java
public class SleepOffsetCommand extends CommandBase /* */
```

#### Fields

- `int newValue`
- `OptionalArg<Integer> offsetArg`  
  _final_
- `float oldValue`
- `FlagArg percentFlag`  
  _final_
- `float value`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `intValue()`
- **method** `public SleepOffsetCommand()`
- **ctor** `super("offset", "server.commands.sleepoffset.desc")`
- **ctor** `withFlagArg("percent", "server.commands.sleepoffset.percent.desc")`

