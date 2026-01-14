# protocol/packets/auth/ServerAuthToken.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/auth/ServerAuthToken.java`

## Types

### class `ServerAuthToken`

```java
public class ServerAuthToken implements Packet /* */
```

#### Fields

- `int arrLen`
- `ServerAuthToken copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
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
- `ServerAuthToken obj`
- `return obj`
- `ServerAuthToken other`
- `int PACKET_ID`  
  _final_
- `byte[] passwordChallenge`  
  _public_
- `int passwordChallengeCount`
- `< passwordChallengeCount`
- `int passwordChallengeCount`
- `int passwordChallengeOffset`
- `int passwordChallengeOffsetSlot`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `String serverAccessToken`  
  _public_
- `int serverAccessTokenLen`
- `int serverAccessTokenLen`
- `int serverAccessTokenOffset`
- `int serverAccessTokenOffsetSlot`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("PasswordChallenge", passwordChallengeCount, 64)`
- **ctor** `arrayTooLong("PasswordChallenge", this.passwordChallenge.length, 64)`
- **method** `ServerAuthToken clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ServerAuthToken deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for ServerAccessToken")`
- **ctor** `error("Offset out of bounds for ServerAccessToken")`
- **ctor** `error("Invalid string length for ServerAccessToken")`
- **ctor** `error("ServerAccessToken exceeds max length 8192")`
- **ctor** `error("Buffer overflow reading ServerAccessToken")`
- **ctor** `error("Invalid offset for PasswordChallenge")`
- **ctor** `error("Offset out of bounds for PasswordChallenge")`
- **ctor** `error("Invalid array count for PasswordChallenge")`
- **ctor** `error("PasswordChallenge exceeds max length 64")`
- **ctor** `error("Buffer overflow reading PasswordChallenge")`
- **ctor** `for(int i = 0; i < passwordChallengeCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(varPos1 + varIntLen + i * 1)`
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
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.serverAccessToken)`
- **ctor** `hashCode(this.passwordChallenge)`
- **ctor** `if(this.serverAccessToken != null)`
- **ctor** `if(this.passwordChallenge != null)`
- **ctor** `if(serverAccessTokenOffset < 0)`
- **ctor** `if(serverAccessTokenLen < 0)`
- **ctor** `if(serverAccessTokenLen > 8192)`
- **ctor** `if(passwordChallengeOffset < 0)`
- **ctor** `if(passwordChallengeCount < 0)`
- **ctor** `if(passwordChallengeCount > 64)`
- **ctor** `if(obj instanceof ServerAuthToken)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ServerAccessToken", serverAccessTokenLen)`
- **ctor** `negativeLength("PasswordChallenge", passwordChallengeCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public ServerAuthToken()`
- **method** `public ServerAuthToken(@Nullable String serverAccessToken, @Nullable byte[] passwordChallenge)`
- **method** `public ServerAuthToken(@Nonnull ServerAuthToken other)`
- **method** `new ServerAuthToken()`
- **method** `new ServerAuthToken()`
- **ctor** `setIntLE(serverAccessTokenOffsetSlot, -1)`
- **ctor** `setIntLE(passwordChallengeOffsetSlot, -1)`
- **ctor** `stringSize(this.serverAccessToken)`
- **ctor** `stringTooLong("ServerAccessToken", serverAccessTokenLen, 8192)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.passwordChallenge.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.serverAccessToken, 8192)`

