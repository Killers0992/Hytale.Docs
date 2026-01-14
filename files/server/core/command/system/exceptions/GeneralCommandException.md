# server/core/command/system/exceptions/GeneralCommandException.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/exceptions/GeneralCommandException.java`

## Types

### class `GeneralCommandException`

```java
public class GeneralCommandException extends CommandException /* */
```

#### Fields

- `Message message`  
  _final_
- `String rawText`
- `return rawText`

#### Methods / Constructors

- **ctor** `catch(Exception e)`
- **ctor** `color(Color.RED)`
- **method** `public GeneralCommandException(@Nonnull Message message)`
- **ctor** `getAnsiMessage()`
- **ctor** `getMessageId()`
- **method** `String getMessageText()`  
  _public_
- **ctor** `getRawText()`
- **ctor** `sendMessage(this.message)`
- **method** `void sendTranslatedMessage(@Nonnull CommandSender sender)`  
  _public_

