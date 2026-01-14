# protocol/packets/auth/PasswordResponse.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/auth/PasswordResponse.java`

## Types

### class `PasswordResponse`

```java
public class PasswordResponse implements Packet
```

#### Fields

- `int arrLen`
- `PasswordResponse copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `byte[] hash`  
  _public_
- `int hashCount`
- `< hashCount`
- `int hashCount`
- `int hashVarLen`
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
- `PasswordResponse obj`
- `return obj`
- `PasswordResponse other`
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

- **ctor** `arrayTooLong("Hash", hashCount, 64)`
- **ctor** `arrayTooLong("Hash", this.hash.length, 64)`
- **method** `PasswordResponse clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `PasswordResponse deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.hash, other.hash)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for Hash")`
- **ctor** `error("Hash exceeds max length 64")`
- **ctor** `error("Buffer overflow reading Hash")`
- **ctor** `for(int i = 0; i < hashCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(pos + i * 1)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.hash)`
- **ctor** `if(this.hash != null)`
- **ctor** `if(hashCount < 0)`
- **ctor** `if(hashCount > 64)`
- **ctor** `if(obj instanceof PasswordResponse)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Hash", hashCount)`
- **method** `public PasswordResponse()`
- **method** `public PasswordResponse(@Nullable byte[] hash)`
- **method** `public PasswordResponse(@Nonnull PasswordResponse other)`
- **method** `new PasswordResponse()`
- **method** `new PasswordResponse()`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(hashCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.hash.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`

