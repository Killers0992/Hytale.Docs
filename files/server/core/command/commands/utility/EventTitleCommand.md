# server/core/command/commands/utility/EventTitleCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/EventTitleCommand.java`

## Types

### class `EventTitleCommand`

```java
public class EventTitleCommand extends CommandBase /* */
```

#### Fields

- `String inputString`
- `boolean isMajor`
- `FlagArg majorFlag`  
  _final_
- `Message MESSAGE_COMMANDS_EVENT_TITLE_TITLE_REQUIRED`  
  _final_
- `Message primaryTitle`
- `OptionalArg<String> primaryTitleArg`  
  _final_
- `String primaryTitleText`
- `String rawArgs`
- `Message secondaryTitle`
- `DefaultArg<String> secondaryTitleArg`  
  _final_
- `String secondaryValue`
- `String titleText`

#### Methods / Constructors

- **ctor** `booleanValue()`
- **method** `public EventTitleCommand()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `extractTitleFromRawInput(rawArgs, context)`
- **method** `String extractTitleFromRawInput(@Nonnull String rawArgs, @Nonnull CommandContext context)`  
  _private_
- **ctor** `get(context)`
- **ctor** `getInputString()`
- **ctor** `raw(primaryTitleText)`
- **ctor** `replace("\"", "")`
- **ctor** `replaceAll("--secondary\\s*=\\s*[^\\s]+", "")`
- **ctor** `replaceAll("--secondary\\s+[^\\s]+", "")`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EVENT_TITLE_TITLE_REQUIRED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EVENT_TITLE_TITLE_REQUIRED)`
- **ctor** `setAllowsExtraArguments(true)`
- **ctor** `showEventTitleToPlayer(playerRef, primaryTitle, secondaryTitle, isMajor)`
- **ctor** `stripCommandName(inputString)`
- **ctor** `super("eventtitle", "server.commands.eventtitle.desc")`
- **ctor** `translation("server.commands.eventtitle.titleRequired")`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `withFlagArg("major", "server.commands.eventtitle.major.desc")`

