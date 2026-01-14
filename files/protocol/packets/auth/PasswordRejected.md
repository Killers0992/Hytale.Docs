# protocol/packets/auth/PasswordRejected.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/auth/PasswordRejected.java`

## Types

### class `PasswordRejected`

```java
public class PasswordRejected implements Packet
```

#### Fields

- `int arrLen`
- `int attemptsRemaining`  
  _public_
- `PasswordRejected copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `byte[] newChallenge`  
  _public_
- `int newChallengeCount`
- `< newChallengeCount`
- `int newChallengeCount`
- `int newChallengeVarLen`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `PasswordRejected obj`
- `return obj`
- `PasswordRejected other`
- `int PACKET_ID`  
  _final_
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

- **ctor** `arrayTooLong("NewChallenge", newChallengeCount, 64)`
- **ctor** `arrayTooLong("NewChallenge", this.newChallenge.length, 64)`
- **method** `PasswordRejected clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `PasswordRejected deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid array count for NewChallenge")`
- **ctor** `error("NewChallenge exceeds max length 64")`
- **ctor** `error("Buffer overflow reading NewChallenge")`
- **ctor** `for(int i = 0; i < newChallengeCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(pos + i * 1)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.newChallenge)`
- **ctor** `hashCode(this.attemptsRemaining)`
- **ctor** `if(this.newChallenge != null)`
- **ctor** `if(newChallengeCount < 0)`
- **ctor** `if(newChallengeCount > 64)`
- **ctor** `if(obj instanceof PasswordRejected)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("NewChallenge", newChallengeCount)`
- **method** `public PasswordRejected()`
- **method** `public PasswordRejected(@Nullable byte[] newChallenge, int attemptsRemaining)`
- **method** `public PasswordRejected(@Nonnull PasswordRejected other)`
- **method** `new PasswordRejected()`
- **method** `new PasswordRejected()`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(newChallengeCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.newChallenge.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`
- **ctor** `writeIntLE(this.attemptsRemaining)`

