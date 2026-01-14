# server/core/command/system/ParseResult.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/ParseResult.java`

## Types

### class `ParseResult`

```java
public class ParseResult
```

#### Fields

- `StringBuilder builder`
- `boolean failed`  
  _private_
- `List<Message> reasons`  
  _private_
- `boolean throwExceptionWhenFailed`  
  _final_

#### Methods / Constructors

- **ctor** `add(reason)`
- **ctor** `addAll(this.reasons, otherMessages)`
- **method** `void fail(@Nonnull Message reason, @Nullable Message... otherMessages)`  
  _public_
- **method** `void fail(@Nonnull Message reason)`  
  _public_
- **method** `boolean failed()`  
  _public_
- **ctor** `for(Message otherMessage : otherMessages)`
- **ctor** `if(this.throwExceptionWhenFailed)`
- **ctor** `if(otherMessages != null)`
- **method** `new ObjectArrayList()`
- **method** `public ParseResult()`
- **method** `public ParseResult(boolean throwExceptionWhenFailed)`
- **ctor** `sendMessage(reason)`
- **method** `void sendMessages(@Nonnull CommandSender sender)`  
  _public_
- **ctor** `this(false)`

