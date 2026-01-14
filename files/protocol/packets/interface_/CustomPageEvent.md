# protocol/packets/interface_/CustomPageEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/CustomPageEvent.java`

## Types

### class `CustomPageEvent`

```java
public class CustomPageEvent implements Packet /* */
```

#### Fields

- `CustomPageEvent copy`
- `return copy`
- `String data`  
  _public_
- `int dataLen`
- `int dataLen`
- `int dataVarLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `CustomPageEvent obj`
- `return obj`
- `CustomPageEvent other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `return true`
- `CustomPageEventType type`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `CustomPageEvent clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `public CustomPageEvent(@Nonnull CustomPageEventType type, @Nullable String data)`
- **method** `public CustomPageEvent(@Nonnull CustomPageEvent other)`
- **method** `new CustomPageEvent()`
- **method** `new CustomPageEvent()`
- **method** `public CustomPageEvent()`
- **method** `CustomPageEvent deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid string length for Data")`
- **ctor** `error("Data exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Data")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.type, this.data })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(dataLen < 0)`
- **ctor** `if(dataLen > 4096000)`
- **ctor** `if(obj instanceof CustomPageEvent)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Data", dataLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.data)`
- **ctor** `stringTooLong("Data", dataLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, this.data, 4096000)`

