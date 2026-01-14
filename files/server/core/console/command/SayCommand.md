# server/core/console/command/SayCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/console/command/SayCommand.java`

## Types

### class `SayCommand`

```java
public class SayCommand extends CommandBase /* */
```

#### Fields

- `String rawArgs`
- `Message result`
- `Color SAY_COMMAND_COLOR`  
  _final_

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "broadcast" })`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `color(SAY_COMMAND_COLOR)`
- **ctor** `color(SAY_COMMAND_COLOR)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `public SayCommand()`
- **ctor** `sendMessage(result)`
- **ctor** `setAllowsExtraArguments(true)`
- **ctor** `super("say", "server.commands.say.desc")`
- **ctor** `trim()`

