# protocol/packets/auth/AuthToken.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/auth/AuthToken.java`

## Types

### class `AuthToken`

```java
public class AuthToken implements Packet /* */
```

#### Fields

- `String accessToken`  
  _public_
- `int accessTokenLen`
- `int accessTokenLen`
- `int accessTokenOffset`
- `int accessTokenOffsetSlot`
- `AuthToken copy`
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
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `AuthToken obj`
- `return obj`
- `AuthToken other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `String serverAuthorizationGrant`  
  _public_
- `int serverAuthorizationGrantLen`
- `int serverAuthorizationGrantLen`
- `int serverAuthorizationGrantOffset`
- `int serverAuthorizationGrantOffsetSlot`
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

- **method** `public AuthToken()`
- **method** `public AuthToken(@Nullable String accessToken, @Nullable String serverAuthorizationGrant)`
- **method** `public AuthToken(@Nonnull AuthToken other)`
- **method** `new AuthToken()`
- **method** `new AuthToken()`
- **method** `AuthToken clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AuthToken deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for AccessToken")`
- **ctor** `error("Offset out of bounds for AccessToken")`
- **ctor** `error("Invalid string length for AccessToken")`
- **ctor** `error("AccessToken exceeds max length 8192")`
- **ctor** `error("Buffer overflow reading AccessToken")`
- **ctor** `error("Invalid offset for ServerAuthorizationGrant")`
- **ctor** `error("Offset out of bounds for ServerAuthorizationGrant")`
- **ctor** `error("Invalid string length for ServerAuthorizationGrant")`
- **ctor** `error("ServerAuthorizationGrant exceeds max length 4096")`
- **ctor** `error("Buffer overflow reading ServerAuthorizationGrant")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `hash(new Object[] { this.accessToken, this.serverAuthorizationGrant })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.accessToken != null)`
- **ctor** `if(this.serverAuthorizationGrant != null)`
- **ctor** `if(accessTokenOffset < 0)`
- **ctor** `if(accessTokenLen < 0)`
- **ctor** `if(accessTokenLen > 8192)`
- **ctor** `if(serverAuthorizationGrantOffset < 0)`
- **ctor** `if(serverAuthorizationGrantLen < 0)`
- **ctor** `if(serverAuthorizationGrantLen > 4096)`
- **ctor** `if(obj instanceof AuthToken)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("AccessToken", accessTokenLen)`
- **ctor** `negativeLength("ServerAuthorizationGrant", serverAuthorizationGrantLen)`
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
- **ctor** `setIntLE(accessTokenOffsetSlot, -1)`
- **ctor** `setIntLE(serverAuthorizationGrantOffsetSlot, -1)`
- **ctor** `stringSize(this.accessToken)`
- **ctor** `stringSize(this.serverAuthorizationGrant)`
- **ctor** `stringTooLong("AccessToken", accessTokenLen, 8192)`
- **ctor** `stringTooLong("ServerAuthorizationGrant", serverAuthorizationGrantLen, 4096)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.accessToken, 8192)`
- **ctor** `writeVarString(buf, this.serverAuthorizationGrant, 4096)`

