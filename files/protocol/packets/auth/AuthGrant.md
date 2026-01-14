# protocol/packets/auth/AuthGrant.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/auth/AuthGrant.java`

## Types

### class `AuthGrant`

```java
public class AuthGrant implements Packet /* */
```

#### Fields

- `String authorizationGrant`  
  _public_
- `int authorizationGrantLen`
- `int authorizationGrantLen`
- `int authorizationGrantOffset`
- `int authorizationGrantOffsetSlot`
- `AuthGrant copy`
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
- `AuthGrant obj`
- `return obj`
- `AuthGrant other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `String serverIdentityToken`  
  _public_
- `int serverIdentityTokenLen`
- `int serverIdentityTokenLen`
- `int serverIdentityTokenOffset`
- `int serverIdentityTokenOffsetSlot`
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

- **method** `public AuthGrant()`
- **method** `public AuthGrant(@Nullable String authorizationGrant, @Nullable String serverIdentityToken)`
- **method** `public AuthGrant(@Nonnull AuthGrant other)`
- **method** `new AuthGrant()`
- **method** `new AuthGrant()`
- **method** `AuthGrant clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AuthGrant deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for AuthorizationGrant")`
- **ctor** `error("Offset out of bounds for AuthorizationGrant")`
- **ctor** `error("Invalid string length for AuthorizationGrant")`
- **ctor** `error("AuthorizationGrant exceeds max length 4096")`
- **ctor** `error("Buffer overflow reading AuthorizationGrant")`
- **ctor** `error("Invalid offset for ServerIdentityToken")`
- **ctor** `error("Offset out of bounds for ServerIdentityToken")`
- **ctor** `error("Invalid string length for ServerIdentityToken")`
- **ctor** `error("ServerIdentityToken exceeds max length 8192")`
- **ctor** `error("Buffer overflow reading ServerIdentityToken")`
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
- **ctor** `hash(new Object[] { this.authorizationGrant, this.serverIdentityToken })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.authorizationGrant != null)`
- **ctor** `if(this.serverIdentityToken != null)`
- **ctor** `if(authorizationGrantOffset < 0)`
- **ctor** `if(authorizationGrantLen < 0)`
- **ctor** `if(authorizationGrantLen > 4096)`
- **ctor** `if(serverIdentityTokenOffset < 0)`
- **ctor** `if(serverIdentityTokenLen < 0)`
- **ctor** `if(serverIdentityTokenLen > 8192)`
- **ctor** `if(obj instanceof AuthGrant)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("AuthorizationGrant", authorizationGrantLen)`
- **ctor** `negativeLength("ServerIdentityToken", serverIdentityTokenLen)`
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
- **ctor** `setIntLE(authorizationGrantOffsetSlot, -1)`
- **ctor** `setIntLE(serverIdentityTokenOffsetSlot, -1)`
- **ctor** `stringSize(this.authorizationGrant)`
- **ctor** `stringSize(this.serverIdentityToken)`
- **ctor** `stringTooLong("AuthorizationGrant", authorizationGrantLen, 4096)`
- **ctor** `stringTooLong("ServerIdentityToken", serverIdentityTokenLen, 8192)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.authorizationGrant, 4096)`
- **ctor** `writeVarString(buf, this.serverIdentityToken, 8192)`

