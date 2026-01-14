# protocol/packets/connection/Connect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/connection/Connect.java`

## Types

### class `Connect`

```java
public class Connect implements Packet
```

#### Fields

- `int arrLen`
- `ClientType clientType`  
  _public_
- `Connect copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `String identityToken`  
  _public_
- `int identityTokenLen`
- `int identityTokenLen`
- `int identityTokenOffset`
- `int identityTokenOffsetSlot`
- `boolean IS_COMPRESSED`  
  _final_
- `String language`  
  _public_
- `int languageLen`
- `int languageLen`
- `int languageOffset`
- `int languageOffsetSlot`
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
- `Connect obj`
- `return obj`
- `Connect other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `int pos4`
- `String protocolHash`  
  _public_
- `byte[] referralData`  
  _public_
- `int referralDataCount`
- `< referralDataCount`
- `int referralDataCount`
- `int referralDataOffset`
- `int referralDataOffsetSlot`
- `HostAddress referralSource`  
  _public_
- `int referralSourceOffset`
- `int referralSourceOffsetSlot`
- `ValidationResult referralSourceResult`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `return true`
- `String username`  
  _public_
- `int usernameLen`
- `int usernameLen`
- `int usernameOffset`
- `int usernameOffsetSlot`
- `UUID uuid`  
  _public_
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`
- `int varPos4`

#### Methods / Constructors

- **ctor** `arrayTooLong("ReferralData", referralDataCount, 4096)`
- **ctor** `arrayTooLong("ReferralData", this.referralData.length, 4096)`
- **method** `Connect clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos4)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `public Connect(@Nonnull String protocolHash, @Nonnull ClientType clientType, @Nullable String language, @Nullable String identityToken, @Nonnull UUID uuid, @Nonnull String username, @Nullable byte[] referralData, @Nullable HostAddress referralSource)`
- **method** `public Connect(@Nonnull Connect other)`
- **method** `new Connect()`
- **method** `new Connect()`
- **method** `public Connect()`
- **method** `Connect deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos4)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 102 bytes")`
- **ctor** `error("Invalid offset for Language")`
- **ctor** `error("Offset out of bounds for Language")`
- **ctor** `error("Invalid string length for Language")`
- **ctor** `error("Language exceeds max length 128")`
- **ctor** `error("Buffer overflow reading Language")`
- **ctor** `error("Invalid offset for IdentityToken")`
- **ctor** `error("Offset out of bounds for IdentityToken")`
- **ctor** `error("Invalid string length for IdentityToken")`
- **ctor** `error("IdentityToken exceeds max length 8192")`
- **ctor** `error("Buffer overflow reading IdentityToken")`
- **ctor** `error("Invalid offset for Username")`
- **ctor** `error("Offset out of bounds for Username")`
- **ctor** `error("Invalid string length for Username")`
- **ctor** `error("Username exceeds max length 16")`
- **ctor** `error("Buffer overflow reading Username")`
- **ctor** `error("Invalid offset for ReferralData")`
- **ctor** `error("Offset out of bounds for ReferralData")`
- **ctor** `error("Invalid array count for ReferralData")`
- **ctor** `error("ReferralData exceeds max length 4096")`
- **ctor** `error("Buffer overflow reading ReferralData")`
- **ctor** `error("Invalid offset for ReferralSource")`
- **ctor** `error("Offset out of bounds for ReferralSource")`
- **ctor** `for(int i = 0; i < referralDataCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(varPos3 + varIntLen + i * 1)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 82)`
- **ctor** `getIntLE(offset + 86)`
- **ctor** `getIntLE(offset + 90)`
- **ctor** `getIntLE(offset + 94)`
- **ctor** `getIntLE(offset + 98)`
- **ctor** `getIntLE(offset + 82)`
- **ctor** `getIntLE(offset + 86)`
- **ctor** `getIntLE(offset + 90)`
- **ctor** `getIntLE(offset + 94)`
- **ctor** `getIntLE(offset + 98)`
- **ctor** `getIntLE(offset + 82)`
- **ctor** `getIntLE(offset + 86)`
- **ctor** `getIntLE(offset + 90)`
- **ctor** `getIntLE(offset + 94)`
- **ctor** `getIntLE(offset + 98)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.protocolHash)`
- **ctor** `hashCode(this.clientType)`
- **ctor** `hashCode(this.language)`
- **ctor** `hashCode(this.identityToken)`
- **ctor** `hashCode(this.uuid)`
- **ctor** `hashCode(this.username)`
- **ctor** `hashCode(this.referralData)`
- **ctor** `hashCode(this.referralSource)`
- **ctor** `if(this.language != null)`
- **ctor** `if(this.identityToken != null)`
- **ctor** `if(this.referralData != null)`
- **ctor** `if(this.referralSource != null)`
- **ctor** `if(languageOffset < 0)`
- **ctor** `if(languageLen < 0)`
- **ctor** `if(languageLen > 128)`
- **ctor** `if(identityTokenOffset < 0)`
- **ctor** `if(identityTokenLen < 0)`
- **ctor** `if(identityTokenLen > 8192)`
- **ctor** `if(usernameOffset < 0)`
- **ctor** `if(usernameLen < 0)`
- **ctor** `if(usernameLen > 16)`
- **ctor** `if(referralDataOffset < 0)`
- **ctor** `if(referralDataCount < 0)`
- **ctor** `if(referralDataCount > 4096)`
- **ctor** `if(referralSourceOffset < 0)`
- **ctor** `if(obj instanceof Connect)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length(buffer, i)`
- **ctor** `length(buffer, i)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Language", languageLen)`
- **ctor** `negativeLength("IdentityToken", identityTokenLen)`
- **ctor** `negativeLength("Username", usernameLen)`
- **ctor** `negativeLength("ReferralData", referralDataCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buffer, i)`
- **ctor** `peek(buffer, i)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readFixedAsciiString(buf, offset + 1, 64)`
- **ctor** `readUUID(buf, offset + 66)`
- **ctor** `readVarString(buf, varPos0, PacketIO.ASCII)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.ASCII)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(languageOffsetSlot, -1)`
- **ctor** `setIntLE(identityTokenOffsetSlot, -1)`
- **ctor** `setIntLE(referralDataOffsetSlot, -1)`
- **ctor** `setIntLE(referralSourceOffsetSlot, -1)`
- **ctor** `stringSize(this.identityToken)`
- **ctor** `stringTooLong("Language", languageLen, 128)`
- **ctor** `stringTooLong("IdentityToken", identityTokenLen, 8192)`
- **ctor** `stringTooLong("Username", usernameLen, 16)`
- **method** `new UUID(0L, 0L)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.referralData.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`
- **ctor** `writeFixedAsciiString(buf, this.protocolHash, 64)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeUUID(buf, this.uuid)`
- **ctor** `writeVarAsciiString(buf, this.language, 128)`
- **ctor** `writeVarAsciiString(buf, this.username, 16)`
- **ctor** `writeVarString(buf, this.identityToken, 8192)`

