# protocol/packets/interface_/ServerPlayerListPlayer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/ServerPlayerListPlayer.java`

## Types

### class `ServerPlayerListPlayer`

```java
public class ServerPlayerListPlayer
```

#### Fields

- `ServerPlayerListPlayer copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ServerPlayerListPlayer obj`
- `return obj`
- `ServerPlayerListPlayer other`
- `int ping`  
  _public_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `return true`
- `String username`  
  _public_
- `int usernameLen`
- `int usernameLen`
- `int usernameVarLen`
- `UUID uuid`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `UUID worldUuid`  
  _public_

#### Methods / Constructors

- **method** `ServerPlayerListPlayer clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ServerPlayerListPlayer deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 37 bytes")`
- **ctor** `error("Invalid string length for Username")`
- **ctor** `error("Username exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Username")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 33)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.worldUuid != null)`
- **ctor** `if(usernameLen < 0)`
- **ctor** `if(usernameLen > 4096000)`
- **ctor** `if(obj instanceof ServerPlayerListPlayer)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Username", usernameLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readUUID(buf, offset + 1)`
- **ctor** `readUUID(buf, offset + 17)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public ServerPlayerListPlayer(@Nonnull UUID uuid, @Nullable String username, @Nullable UUID worldUuid, int ping)`
- **method** `public ServerPlayerListPlayer(@Nonnull ServerPlayerListPlayer other)`
- **method** `new ServerPlayerListPlayer()`
- **method** `new ServerPlayerListPlayer()`
- **method** `public ServerPlayerListPlayer()`
- **ctor** `stringSize(this.username)`
- **ctor** `stringTooLong("Username", usernameLen, 4096000)`
- **method** `new UUID(0L, 0L)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.ping)`
- **ctor** `writeUUID(buf, this.uuid)`
- **ctor** `writeUUID(buf, this.worldUuid)`
- **ctor** `writeVarString(buf, this.username, 4096000)`
- **ctor** `writeZero(16)`

