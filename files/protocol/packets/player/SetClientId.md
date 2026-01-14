# protocol/packets/player/SetClientId.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/SetClientId.java`

## Types

### class `SetClientId`

```java
public class SetClientId implements Packet /* */
```

#### Fields

- `int clientId`  
  _public_
- `SetClientId copy`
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
- `SetClientId obj`
- `return obj`
- `SetClientId other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetClientId clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetClientId deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SetClientId)`
- **ctor** `return(this.clientId == other.clientId)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetClientId()`
- **method** `public SetClientId(int clientId)`
- **method** `public SetClientId(@Nonnull SetClientId other)`
- **method** `new SetClientId()`
- **method** `new SetClientId()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.clientId)`

