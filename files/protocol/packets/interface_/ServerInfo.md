# protocol/packets/interface_/ServerInfo.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/ServerInfo.java`

## Types

### class `ServerInfo`

```java
public class ServerInfo implements Packet /* */
```

#### Fields

- `ServerInfo copy`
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
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ServerInfo obj`
- `return obj`
- `ServerInfo other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `String serverName`  
  _public_
- `int serverNameLen`
- `int serverNameLen`
- `int serverNameOffset`
- `int serverNameOffsetSlot`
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

- **method** `ServerInfo clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ServerInfo deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for ServerName")`
- **ctor** `error("Offset out of bounds for ServerName")`
- **ctor** `error("Invalid string length for ServerName")`
- **ctor** `error("ServerName exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ServerName")`
- **ctor** `error("Invalid offset for Motd")`
- **ctor** `error("Offset out of bounds for Motd")`
- **ctor** `error("Invalid string length for Motd")`
- **ctor** `error("Motd exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Motd")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.serverName != null)`
- **ctor** `if(this.motd != null)`
- **ctor** `if(serverNameOffset < 0)`
- **ctor** `if(serverNameLen < 0)`
- **ctor** `if(serverNameLen > 4096000)`
- **ctor** `if(motdOffset < 0)`
- **ctor** `if(motdLen < 0)`
- **ctor** `if(motdLen > 4096000)`
- **ctor** `if(obj instanceof ServerInfo)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ServerName", serverNameLen)`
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
- **method** `public ServerInfo()`
- **method** `public ServerInfo(@Nullable String serverName, @Nullable String motd, int maxPlayers)`
- **method** `public ServerInfo(@Nonnull ServerInfo other)`
- **method** `new ServerInfo()`
- **method** `new ServerInfo()`
- **ctor** `setIntLE(serverNameOffsetSlot, -1)`
- **ctor** `setIntLE(motdOffsetSlot, -1)`
- **ctor** `stringSize(this.serverName)`
- **ctor** `stringSize(this.motd)`
- **ctor** `stringTooLong("ServerName", serverNameLen, 4096000)`
- **ctor** `stringTooLong("Motd", motdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.maxPlayers)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.serverName, 4096000)`
- **ctor** `writeVarString(buf, this.motd, 4096000)`

