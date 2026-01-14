# protocol/packets/interface_/CustomUICommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/CustomUICommand.java`

## Types

### class `CustomUICommand`

```java
public class CustomUICommand
```

#### Fields

- `CustomUICommand copy`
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
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `CustomUICommand obj`
- `return obj`
- `CustomUICommand other`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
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
- `int sl`
- `int startPos`
- `String text`  
  _public_
- `int textLen`
- `int textLen`
- `int textOffset`
- `int textOffsetSlot`
- `return true`
- `CustomUICommandType type`  
  _public_
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`
- `int varPos2`

#### Methods / Constructors

- **method** `CustomUICommand clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `public CustomUICommand(@Nonnull CustomUICommandType type, @Nullable String selector, @Nullable String data, @Nullable String text)`
- **method** `public CustomUICommand(@Nonnull CustomUICommand other)`
- **method** `new CustomUICommand()`
- **method** `new CustomUICommand()`
- **method** `public CustomUICommand()`
- **method** `CustomUICommand deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 14 bytes")`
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
- **ctor** `error("Invalid offset for Text")`
- **ctor** `error("Offset out of bounds for Text")`
- **ctor** `error("Invalid string length for Text")`
- **ctor** `error("Text exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Text")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `hash(new Object[] { this.type, this.selector, this.data, this.text })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.selector != null)`
- **ctor** `if(this.data != null)`
- **ctor** `if(this.text != null)`
- **ctor** `if(selectorOffset < 0)`
- **ctor** `if(selectorLen < 0)`
- **ctor** `if(selectorLen > 4096000)`
- **ctor** `if(dataOffset < 0)`
- **ctor** `if(dataLen < 0)`
- **ctor** `if(dataLen > 4096000)`
- **ctor** `if(textOffset < 0)`
- **ctor** `if(textLen < 0)`
- **ctor** `if(textLen > 4096000)`
- **ctor** `if(obj instanceof CustomUICommand)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Selector", selectorLen)`
- **ctor** `negativeLength("Data", dataLen)`
- **ctor** `negativeLength("Text", textLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(selectorOffsetSlot, -1)`
- **ctor** `setIntLE(dataOffsetSlot, -1)`
- **ctor** `setIntLE(textOffsetSlot, -1)`
- **ctor** `stringSize(this.selector)`
- **ctor** `stringSize(this.data)`
- **ctor** `stringSize(this.text)`
- **ctor** `stringTooLong("Selector", selectorLen, 4096000)`
- **ctor** `stringTooLong("Data", dataLen, 4096000)`
- **ctor** `stringTooLong("Text", textLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.selector, 4096000)`
- **ctor** `writeVarString(buf, this.data, 4096000)`
- **ctor** `writeVarString(buf, this.text, 4096000)`

