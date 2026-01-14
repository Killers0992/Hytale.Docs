# protocol/packets/auth/Status.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/auth/Status.java`

## Types

### class `Status`

```java
public class Status implements Packet /* */
```

#### Fields

- `Status copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int maxPlayers`  
  _public_
- `String motd`  
  _public_
- `int motdLen`
- `int motdLen`
- `int motdOffset`
- `int motdOffsetSlot`
- `String name`  
  _public_
- `int nameLen`
- `int nameLen`
- `int nameOffset`
- `int nameOffsetSlot`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `Status obj`
- `return obj`
- `Status other`
- `int PACKET_ID`  
  _final_
- `int playerCount`  
  _public_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `Status clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Status deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 17 bytes")`
- **ctor** `error("Invalid offset for Name")`
- **ctor** `error("Offset out of bounds for Name")`
- **ctor** `error("Invalid string length for Name")`
- **ctor** `error("Name exceeds max length 128")`
- **ctor** `error("Buffer overflow reading Name")`
- **ctor** `error("Invalid offset for Motd")`
- **ctor** `error("Offset out of bounds for Motd")`
- **ctor** `error("Invalid string length for Motd")`
- **ctor** `error("Motd exceeds max length 512")`
- **ctor** `error("Buffer overflow reading Motd")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.name != null)`
- **ctor** `if(this.motd != null)`
- **ctor** `if(nameOffset < 0)`
- **ctor** `if(nameLen < 0)`
- **ctor** `if(nameLen > 128)`
- **ctor** `if(motdOffset < 0)`
- **ctor** `if(motdLen < 0)`
- **ctor** `if(motdLen > 512)`
- **ctor** `if(obj instanceof Status)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Name", nameLen)`
- **ctor** `negativeLength("Motd", motdLen)`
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
- **ctor** `setIntLE(nameOffsetSlot, -1)`
- **ctor** `setIntLE(motdOffsetSlot, -1)`
- **method** `public Status(@Nullable String name, @Nullable String motd, int playerCount, int maxPlayers)`
- **method** `public Status()`
- **method** `public Status(@Nonnull Status other)`
- **method** `new Status()`
- **method** `new Status()`
- **ctor** `stringSize(this.name)`
- **ctor** `stringSize(this.motd)`
- **ctor** `stringTooLong("Name", nameLen, 128)`
- **ctor** `stringTooLong("Motd", motdLen, 512)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.playerCount)`
- **ctor** `writeIntLE(this.maxPlayers)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.name, 128)`
- **ctor** `writeVarString(buf, this.motd, 512)`

