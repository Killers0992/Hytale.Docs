# server/core/util/MessageUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/MessageUtil.java`

## Types

### class `MessageUtil`

```java
public class MessageUtil
```

#### Fields

- `List<Message> children`
- `String color`
- `Color color`
- `int colorId`
- `int depth`
- `int i`
- `return i`
- `int i`
- `return i`
- `int i`
- `int len`
- `< len`
- `FormattedMessage msg`
- `FormattedMessage msg`
- `AttributedStringBuilder sb`
- `AttributedStyle style`

#### Methods / Constructors

- **method** `new AttributedStringBuilder()`
- **method** `int findMatchingBrace(@Nonnull String text, int start)`  
  _static_
- **ctor** `for(Message child : children)`
- **ctor** `for(int i = start; i < len; i++)`
- **ctor** `foreground(colorId)`
- **method** `String formatText(String text, @Nullable Map<String, ParamValue> params, @Nullable Map<String, FormattedMessage> messageParams)`  
  _static_
- **ctor** `getChildren()`
- **ctor** `getColor()`
- **ctor** `hexToStyle(color)`
- **method** `AttributedStyle hexToStyle(@Nonnull String str)`  
  _static_
- **ctor** `length()`
- **ctor** `parseColor(str)`
- **ctor** `roundRgbColor(color.red & 0xFF, color.green & 0xFF, color.blue & 0xFF, 256)`
- **method** `void sendFailureReply(@Nonnull PlayerRef playerRef, int token, @Nonnull Message message)`  
  _static_
- **method** `void sendSuccessReply(@Nonnull PlayerRef playerRef, int token)`  
  _static_
- **ctor** `sendSuccessReply(playerRef, token, null)`
- **method** `void sendSuccessReply(@Nonnull PlayerRef playerRef, int token, @Nullable Message message)`  
  _static_
- **method** `AttributedString toAnsiString(@Nonnull Message message)`  
  _static_
- **ctor** `toAttributedString()`
- **method** `int trimEnd(@Nonnull String text, int start, int end)`  
  _static_
- **method** `int trimStart(@Nonnull String text, int start, int end)`  
  _static_

