# protocol/HostAddress.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/HostAddress.java`

## Types

### class `HostAddress`

```java
public class HostAddress
```

#### Fields

- `HostAddress copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String host`  
  _public_
- `int hostLen`
- `int hostLen`
- `int hostVarLen`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `HostAddress obj`
- `return obj`
- `HostAddress other`
- `short port`  
  _public_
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

- **method** `HostAddress clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `HostAddress deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid string length for Host")`
- **ctor** `error("Host exceeds max length 256")`
- **ctor** `error("Buffer overflow reading Host")`
- **ctor** `getShortLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **method** `public HostAddress(@Nonnull String host, short port)`
- **method** `public HostAddress(@Nonnull HostAddress other)`
- **method** `new HostAddress()`
- **method** `new HostAddress()`
- **method** `public HostAddress()`
- **ctor** `if(hostLen < 0)`
- **ctor** `if(hostLen > 256)`
- **ctor** `if(obj instanceof HostAddress)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Host", hostLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.host)`
- **ctor** `stringTooLong("Host", hostLen, 256)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeShortLE(this.port)`
- **ctor** `writeVarString(buf, this.host, 256)`

