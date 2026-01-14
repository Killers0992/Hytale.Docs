# server/core/command/commands/utility/NotifyCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/NotifyCommand.java`

## Types

### class `NotifyCommand`

```java
public class NotifyCommand extends CommandBase /* */
```

#### Fields

- `String[] args`
- `String firstArg`
- `int i`
- `String inputString`
- `Message message`
- `StringBuilder messageBuilder`
- `int messageStartIndex`
- `String messageString`
- `String rawArgs`
- `Message senderName`
- `NotificationStyle style`

#### Methods / Constructors

- **ctor** `append(' ')`
- **ctor** `append(args[i])`
- **ctor** `catch(IllegalArgumentException illegalArgumentException)`
- **ctor** `catch(IllegalArgumentException e)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(int i = messageStartIndex; i < args.length; i++)`
- **ctor** `getInputString()`
- **ctor** `if(args.length == 0)`
- **ctor** `if(args.length >= 2)`
- **ctor** `if(i > messageStartIndex)`
- **method** `public NotifyCommand()`
- **ctor** `parse(messageString)`
- **ctor** `raw(messageString)`
- **ctor** `sendNotificationToUniverse(message, senderName, "announcement", null, style)`
- **ctor** `setAllowsExtraArguments(true)`
- **ctor** `split("\\s+")`
- **method** `new StringBuilder()`
- **ctor** `super("notify", "server.commands.notify.desc")`
- **ctor** `toString()`
- **ctor** `trim()`

