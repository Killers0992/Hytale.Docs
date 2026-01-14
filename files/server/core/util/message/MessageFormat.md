# server/core/util/message/MessageFormat.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/message/MessageFormat.java`

## Types

### class `MessageFormat`

```java
final class MessageFormat
```

#### Fields

- `Message[] array`
- `Message delim`
- `Message DISABLED`  
  _final_
- `Message ENABLED`  
  _final_
- `int i`
- `int LIST_MAX_INLINE_VALUES`  
  _final_
- `Message msg`
- `return msg`
- `return msg`
- `Message separator`

#### Methods / Constructors

- **ctor** `color(Color.GREEN)`
- **ctor** `color(Color.RED)`
- **ctor** `empty()`
- **method** `Message enabled(boolean b)`  
  _static_
- **ctor** `for(int i = 0; i < array.length; i++)`
- **ctor** `for(Message value : values)`
- **ctor** `if(header != null)`
- **ctor** `insert(array[i])`
- **ctor** `insert(separator)`
- **ctor** `insert(delim)`
- **method** `Message list(@Nullable Message header, @Nonnull Collection<Message> values)`  
  _static_
- **ctor** `raw("\n")`
- **ctor** `toArray(x$0 -> new Message[x$0])`
- **ctor** `translation("server.formatting.list.itemSeparator")`

