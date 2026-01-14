# protocol/packets/serveraccess/SetServerAccess.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/serveraccess/SetServerAccess.java`

## Types

### class `SetServerAccess`

```java
public class SetServerAccess implements Packet /* */
```

#### Fields

- `Access access`  
  _public_
- `SetServerAccess copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `SetServerAccess obj`
- `return obj`
- `SetServerAccess other`
- `int PACKET_ID`  
  _final_
- `String password`  
  _public_
- `int passwordLen`
- `int passwordLen`
- `int passwordVarLen`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetServerAccess clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetServerAccess deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid string length for Password")`
- **ctor** `error("Password exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Password")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.access, this.password })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(passwordLen < 0)`
- **ctor** `if(passwordLen > 4096000)`
- **ctor** `if(obj instanceof SetServerAccess)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Password", passwordLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetServerAccess(@Nonnull Access access, @Nullable String password)`
- **method** `public SetServerAccess(@Nonnull SetServerAccess other)`
- **method** `new SetServerAccess()`
- **method** `new SetServerAccess()`
- **method** `public SetServerAccess()`
- **ctor** `stringSize(this.password)`
- **ctor** `stringTooLong("Password", passwordLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, this.password, 4096000)`

