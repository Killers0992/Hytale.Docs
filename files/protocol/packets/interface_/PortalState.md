# protocol/packets/interface_/PortalState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/PortalState.java`

## Types

### class `PortalState`

```java
public class PortalState
```

#### Fields

- `boolean breaching`  
  _public_
- `PortalState copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `PortalState obj`
- `return obj`
- `PortalState other`
- `int remainingSeconds`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `PortalState clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `PortalState deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof PortalState)`
- **method** `public PortalState()`
- **method** `public PortalState(int remainingSeconds, boolean breaching)`
- **method** `public PortalState(@Nonnull PortalState other)`
- **method** `new PortalState()`
- **method** `new PortalState()`
- **ctor** `return(this.remainingSeconds == other.remainingSeconds && this.breaching == other.breaching)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.breaching ? 1 : 0)`
- **ctor** `writeIntLE(this.remainingSeconds)`

