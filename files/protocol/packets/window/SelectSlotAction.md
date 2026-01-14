# protocol/packets/window/SelectSlotAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/window/SelectSlotAction.java`

## Types

### class `SelectSlotAction`

```java
public class SelectSlotAction extends WindowAction /* */
```

#### Fields

- `SelectSlotAction copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SelectSlotAction obj`
- `return obj`
- `SelectSlotAction other`
- `int slot`  
  _public_
- `int startPos`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SelectSlotAction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SelectSlotAction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SelectSlotAction)`
- **ctor** `return(this.slot == other.slot)`
- **method** `public SelectSlotAction()`
- **method** `public SelectSlotAction(int slot)`
- **method** `public SelectSlotAction(@Nonnull SelectSlotAction other)`
- **method** `new SelectSlotAction()`
- **method** `new SelectSlotAction()`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.slot)`
- **ctor** `writerIndex()`

