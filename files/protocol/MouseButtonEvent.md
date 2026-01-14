# protocol/MouseButtonEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/MouseButtonEvent.java`

## Types

### class `MouseButtonEvent`

```java
public class MouseButtonEvent
```

#### Fields

- `byte clicks`  
  _public_
- `MouseButtonEvent copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `MouseButtonType mouseButtonType`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `MouseButtonEvent obj`
- `return obj`
- `MouseButtonEvent other`
- `MouseButtonState state`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `MouseButtonEvent clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `MouseButtonEvent deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 3 bytes")`
- **ctor** `getByte(offset + 2)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof MouseButtonEvent)`
- **method** `public MouseButtonEvent(@Nonnull MouseButtonType mouseButtonType, @Nonnull MouseButtonState state, byte clicks)`
- **method** `public MouseButtonEvent(@Nonnull MouseButtonEvent other)`
- **method** `new MouseButtonEvent()`
- **method** `new MouseButtonEvent()`
- **method** `public MouseButtonEvent()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.clicks)`

