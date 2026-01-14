# protocol/packets/interface_/OpenChatWithCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/OpenChatWithCommand.java`

## Types

### class `OpenChatWithCommand`

```java
public class OpenChatWithCommand implements Packet
```

#### Fields

- `String command`  
  _public_
- `int commandLen`
- `int commandLen`
- `int commandVarLen`
- `OpenChatWithCommand copy`
- `return copy`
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
- `OpenChatWithCommand obj`
- `return obj`
- `OpenChatWithCommand other`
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

- **method** `OpenChatWithCommand clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `OpenChatWithCommand deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.command, other.command)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid string length for Command")`
- **ctor** `error("Command exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Command")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.command })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(commandLen < 0)`
- **ctor** `if(commandLen > 4096000)`
- **ctor** `if(obj instanceof OpenChatWithCommand)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Command", commandLen)`
- **method** `public OpenChatWithCommand()`
- **method** `public OpenChatWithCommand(@Nullable String command)`
- **method** `public OpenChatWithCommand(@Nonnull OpenChatWithCommand other)`
- **method** `new OpenChatWithCommand()`
- **method** `new OpenChatWithCommand()`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.command)`
- **ctor** `stringTooLong("Command", commandLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, this.command, 4096000)`

