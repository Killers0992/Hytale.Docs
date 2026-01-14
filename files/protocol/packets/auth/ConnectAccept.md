# protocol/packets/auth/ConnectAccept.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/auth/ConnectAccept.java`

## Types

### class `ConnectAccept`

```java
public class ConnectAccept implements Packet
```

#### Fields

- `int arrLen`
- `ConnectAccept copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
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
- `ConnectAccept obj`
- `return obj`
- `ConnectAccept other`
- `int PACKET_ID`  
  _final_
- `byte[] passwordChallenge`  
  _public_
- `int passwordChallengeCount`
- `< passwordChallengeCount`
- `int passwordChallengeCount`
- `int passwordChallengeVarLen`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("PasswordChallenge", passwordChallengeCount, 64)`
- **ctor** `arrayTooLong("PasswordChallenge", this.passwordChallenge.length, 64)`
- **method** `ConnectAccept clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `public ConnectAccept()`
- **method** `public ConnectAccept(@Nullable byte[] passwordChallenge)`
- **method** `public ConnectAccept(@Nonnull ConnectAccept other)`
- **method** `new ConnectAccept()`
- **method** `new ConnectAccept()`
- **method** `ConnectAccept deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.passwordChallenge, other.passwordChallenge)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for PasswordChallenge")`
- **ctor** `error("PasswordChallenge exceeds max length 64")`
- **ctor** `error("Buffer overflow reading PasswordChallenge")`
- **ctor** `for(int i = 0; i < passwordChallengeCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(pos + i * 1)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.passwordChallenge)`
- **ctor** `if(this.passwordChallenge != null)`
- **ctor** `if(passwordChallengeCount < 0)`
- **ctor** `if(passwordChallengeCount > 64)`
- **ctor** `if(obj instanceof ConnectAccept)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("PasswordChallenge", passwordChallengeCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(passwordChallengeCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.passwordChallenge.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`

