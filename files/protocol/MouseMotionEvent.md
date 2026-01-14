# protocol/MouseMotionEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/MouseMotionEvent.java`

## Types

### class `MouseMotionEvent`

```java
public class MouseMotionEvent
```

#### Fields

- `int arrLen`
- `MouseMotionEvent copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int MAX_SIZE`  
  _final_
- `MouseButtonType[] mouseButtonType`  
  _public_
- `int mouseButtonTypeCount`
- `< mouseButtonTypeCount`
- `int mouseButtonTypeCount`
- `int mouseButtonTypeVarLen`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `MouseMotionEvent obj`
- `return obj`
- `MouseMotionEvent other`
- `int pos`
- `int pos`
- `int pos`
- `Vector2i relativeMotion`  
  _public_
- `int result`
- `return result`
- `int size`
- `return size`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("MouseButtonType", mouseButtonTypeCount, 4096000)`
- **ctor** `arrayTooLong("MouseButtonType", this.mouseButtonType.length, 4096000)`
- **method** `MouseMotionEvent clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `MouseMotionEvent deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid array count for MouseButtonType")`
- **ctor** `error("MouseButtonType exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading MouseButtonType")`
- **ctor** `for(int i = 0; i < mouseButtonTypeCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.relativeMotion)`
- **ctor** `if(this.relativeMotion != null)`
- **ctor** `if(this.mouseButtonType != null)`
- **ctor** `if(mouseButtonTypeCount < 0)`
- **ctor** `if(mouseButtonTypeCount > 4096000)`
- **ctor** `if(obj instanceof MouseMotionEvent)`
- **ctor** `length(buffer, pos)`
- **method** `public MouseMotionEvent()`
- **method** `public MouseMotionEvent(@Nullable MouseButtonType[] mouseButtonType, @Nullable Vector2i relativeMotion)`
- **method** `public MouseMotionEvent(@Nonnull MouseMotionEvent other)`
- **method** `new MouseMotionEvent()`
- **method** `new MouseMotionEvent()`
- **ctor** `negativeLength("MouseButtonType", mouseButtonTypeCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(mouseButtonTypeCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.mouseButtonType.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(8)`

