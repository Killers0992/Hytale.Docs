# protocol/packets/serveraccess/UpdateServerAccess.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/serveraccess/UpdateServerAccess.java`

## Types

### class `UpdateServerAccess`

```java
public class UpdateServerAccess implements Packet
```

#### Fields

- `Access access`  
  _public_
- `int arrLen`
- `< arrLen`
- `UpdateServerAccess copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `HostAddress[] hosts`  
  _public_
- `int hostsCount`
- `< hostsCount`
- `int hostsCount`
- `< hostsCount`
- `int hostsSize`
- `int hostsVarLen`
- `int i`
- `int i`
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
- `UpdateServerAccess obj`
- `return obj`
- `UpdateServerAccess other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `ValidationResult structResult`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("Hosts", hostsCount, 4096000)`
- **ctor** `arrayTooLong("Hosts", this.hosts.length, 4096000)`
- **method** `UpdateServerAccess clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateServerAccess deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid array count for Hosts")`
- **ctor** `error("Hosts exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < hostsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < hostsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.access)`
- **ctor** `if(this.hosts != null)`
- **ctor** `if(this.hosts != null)`
- **ctor** `if(hostsCount < 0)`
- **ctor** `if(hostsCount > 4096000)`
- **ctor** `if(obj instanceof UpdateServerAccess)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Hosts", hostsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(hostsCount)`
- **method** `public UpdateServerAccess(@Nonnull Access access, @Nullable HostAddress[] hosts)`
- **method** `public UpdateServerAccess(@Nonnull UpdateServerAccess other)`
- **method** `new UpdateServerAccess()`
- **method** `new UpdateServerAccess()`
- **method** `public UpdateServerAccess()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.hosts.length)`
- **ctor** `writeByte(nullBits)`

