# protocol/packets/interface_/ChatMessage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/ChatMessage.java`

## Types

### class `ChatMessage`

```java
public class ChatMessage implements Packet
```

#### Fields

- `ChatMessage copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `String message`  
  _public_
- `int messageLen`
- `int messageLen`
- `int messageVarLen`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ChatMessage obj`
- `return obj`
- `ChatMessage other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public ChatMessage()`
- **method** `public ChatMessage(@Nullable String message)`
- **method** `public ChatMessage(@Nonnull ChatMessage other)`
- **method** `new ChatMessage()`
- **method** `new ChatMessage()`
- **method** `ChatMessage clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ChatMessage deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.message, other.message)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid string length for Message")`
- **ctor** `error("Message exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Message")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.message })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(messageLen < 0)`
- **ctor** `if(messageLen > 4096000)`
- **ctor** `if(obj instanceof ChatMessage)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Message", messageLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.message)`
- **ctor** `stringTooLong("Message", messageLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, this.message, 4096000)`

