# protocol/TeleportAck.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/TeleportAck.java`

## Types

### class `TeleportAck`

```java
public class TeleportAck
```

#### Fields

- `TeleportAck copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `TeleportAck obj`
- `return obj`
- `TeleportAck other`
- `byte teleportId`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `TeleportAck clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `TeleportAck deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `getByte(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof TeleportAck)`
- **ctor** `return(this.teleportId == other.teleportId)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public TeleportAck()`
- **method** `public TeleportAck(byte teleportId)`
- **method** `public TeleportAck(@Nonnull TeleportAck other)`
- **method** `new TeleportAck()`
- **method** `new TeleportAck()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.teleportId)`

