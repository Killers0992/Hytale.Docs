# protocol/packets/interface_/CustomUIEventBinding.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/CustomUIEventBinding.java`

## Types

### class `CustomUIEventBinding`

```java
public class CustomUIEventBinding
```

#### Fields

- `CustomUIEventBinding copy`
- `return copy`
- `String data`  
  _public_
- `int dataLen`
- `int dataLen`
- `int dataOffset`
- `int dataOffsetSlot`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean locksInterface`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `CustomUIEventBinding obj`
- `return obj`
- `CustomUIEventBinding other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `String selector`  
  _public_
- `int selectorLen`
- `int selectorLen`
- `int selectorOffset`
- `int selectorOffsetSlot`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `return true`
- `CustomUIEventBindingType type`  
  _public_
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `CustomUIEventBinding clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `public CustomUIEventBinding(@Nonnull CustomUIEventBindingType type, @Nullable String selector, @Nullable String data, boolean locksInterface)`
- **method** `public CustomUIEventBinding(@Nonnull CustomUIEventBinding other)`
- **method** `new CustomUIEventBinding()`
- **method** `new CustomUIEventBinding()`
- **method** `public CustomUIEventBinding()`
- **method** `CustomUIEventBinding deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 11 bytes")`
- **ctor** `error("Invalid offset for Selector")`
- **ctor** `error("Offset out of bounds for Selector")`
- **ctor** `error("Invalid string length for Selector")`
- **ctor** `error("Selector exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Selector")`
- **ctor** `error("Invalid offset for Data")`
- **ctor** `error("Offset out of bounds for Data")`
- **ctor** `error("Invalid string length for Data")`
- **ctor** `error("Data exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Data")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 3)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 3)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 3)`
- **ctor** `getIntLE(offset + 7)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.selector != null)`
- **ctor** `if(this.data != null)`
- **ctor** `if(selectorOffset < 0)`
- **ctor** `if(selectorLen < 0)`
- **ctor** `if(selectorLen > 4096000)`
- **ctor** `if(dataOffset < 0)`
- **ctor** `if(dataLen < 0)`
- **ctor** `if(dataLen > 4096000)`
- **ctor** `if(obj instanceof CustomUIEventBinding)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Selector", selectorLen)`
- **ctor** `negativeLength("Data", dataLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(selectorOffsetSlot, -1)`
- **ctor** `setIntLE(dataOffsetSlot, -1)`
- **ctor** `stringSize(this.selector)`
- **ctor** `stringSize(this.data)`
- **ctor** `stringTooLong("Selector", selectorLen, 4096000)`
- **ctor** `stringTooLong("Data", dataLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.locksInterface ? 1 : 0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.selector, 4096000)`
- **ctor** `writeVarString(buf, this.data, 4096000)`

