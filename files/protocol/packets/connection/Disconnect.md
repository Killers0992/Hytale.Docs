# protocol/packets/connection/Disconnect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/connection/Disconnect.java`

## Types

### class `Disconnect`

```java
public class Disconnect implements Packet
```

#### Fields

- `Disconnect copy`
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
- `Disconnect obj`
- `return obj`
- `Disconnect other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `String reason`  
  _public_
- `int reasonLen`
- `int reasonLen`
- `int reasonVarLen`
- `int size`
- `return size`
- `int sl`
- `return true`
- `DisconnectType type`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `Disconnect clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Disconnect deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `public Disconnect(@Nullable String reason, @Nonnull DisconnectType type)`
- **method** `public Disconnect(@Nonnull Disconnect other)`
- **method** `new Disconnect()`
- **method** `new Disconnect()`
- **method** `public Disconnect()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid string length for Reason")`
- **ctor** `error("Reason exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Reason")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.reason, this.type })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(reasonLen < 0)`
- **ctor** `if(reasonLen > 4096000)`
- **ctor** `if(obj instanceof Disconnect)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Reason", reasonLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.reason)`
- **ctor** `stringTooLong("Reason", reasonLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, this.reason, 4096000)`

