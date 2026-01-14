# protocol/packets/serveraccess/RequestServerAccess.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/serveraccess/RequestServerAccess.java`

## Types

### class `RequestServerAccess`

```java
public class RequestServerAccess implements Packet /* */
```

#### Fields

- `Access access`  
  _public_
- `RequestServerAccess copy`
- `return copy`
- `short externalPort`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `RequestServerAccess obj`
- `return obj`
- `RequestServerAccess other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `RequestServerAccess clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `RequestServerAccess deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 3 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getShortLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof RequestServerAccess)`
- **method** `public RequestServerAccess(@Nonnull Access access, short externalPort)`
- **method** `public RequestServerAccess(@Nonnull RequestServerAccess other)`
- **method** `new RequestServerAccess()`
- **method** `new RequestServerAccess()`
- **method** `public RequestServerAccess()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeShortLE(this.externalPort)`

