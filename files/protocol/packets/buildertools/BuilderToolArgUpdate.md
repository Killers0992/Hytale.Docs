# protocol/packets/buildertools/BuilderToolArgUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolArgUpdate.java`

## Types

### class `BuilderToolArgUpdate`

```java
public class BuilderToolArgUpdate implements Packet
```

#### Fields

- `BuilderToolArgUpdate copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `BuilderToolArgGroup group`  
  _public_
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `boolean IS_COMPRESSED`  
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
- `BuilderToolArgUpdate obj`
- `return obj`
- `BuilderToolArgUpdate other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int section`  
  _public_
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int slot`  
  _public_
- `int startPos`
- `int token`  
  _public_
- `return true`
- `String value`  
  _public_
- `int valueLen`
- `int valueLen`
- `int valueOffset`
- `int valueOffsetSlot`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `public BuilderToolArgUpdate(int token, int section, int slot, @Nonnull BuilderToolArgGroup group, @Nullable String id, @Nullable String value)`
- **method** `public BuilderToolArgUpdate(@Nonnull BuilderToolArgUpdate other)`
- **method** `new BuilderToolArgUpdate()`
- **method** `new BuilderToolArgUpdate()`
- **method** `public BuilderToolArgUpdate()`
- **method** `BuilderToolArgUpdate clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolArgUpdate deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 22 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Value")`
- **ctor** `error("Offset out of bounds for Value")`
- **ctor** `error("Invalid string length for Value")`
- **ctor** `error("Value exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Value")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.id != null)`
- **ctor** `if(this.value != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(valueOffset < 0)`
- **ctor** `if(valueLen < 0)`
- **ctor** `if(valueLen > 4096000)`
- **ctor** `if(obj instanceof BuilderToolArgUpdate)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Value", valueLen)`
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
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(valueOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringSize(this.value)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **ctor** `stringTooLong("Value", valueLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.token)`
- **ctor** `writeIntLE(this.section)`
- **ctor** `writeIntLE(this.slot)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeVarString(buf, this.value, 4096000)`

