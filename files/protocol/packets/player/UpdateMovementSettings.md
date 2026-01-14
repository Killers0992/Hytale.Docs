# protocol/packets/player/UpdateMovementSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/UpdateMovementSettings.java`

## Types

### class `UpdateMovementSettings`

```java
public class UpdateMovementSettings implements Packet /* */
```

#### Fields

- `UpdateMovementSettings copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `MovementSettings movementSettings`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `UpdateMovementSettings obj`
- `return obj`
- `UpdateMovementSettings other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateMovementSettings clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateMovementSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.movementSettings, other.movementSettings)`
- **ctor** `error("Buffer too small: expected at least 252 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.movementSettings })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.movementSettings != null)`
- **ctor** `if(obj instanceof UpdateMovementSettings)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `public UpdateMovementSettings()`
- **method** `public UpdateMovementSettings(@Nullable MovementSettings movementSettings)`
- **method** `public UpdateMovementSettings(@Nonnull UpdateMovementSettings other)`
- **method** `new UpdateMovementSettings()`
- **method** `new UpdateMovementSettings()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(251)`

