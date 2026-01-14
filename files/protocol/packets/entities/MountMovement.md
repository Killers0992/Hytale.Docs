# protocol/packets/entities/MountMovement.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/entities/MountMovement.java`

## Types

### class `MountMovement`

```java
public class MountMovement implements Packet /* */
```

#### Fields

- `Position absolutePosition`  
  _public_
- `Direction bodyOrientation`  
  _public_
- `MountMovement copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `MovementStates movementStates`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `MountMovement obj`
- `return obj`
- `MountMovement other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `MountMovement clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `MountMovement deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 25)`
- **ctor** `deserialize(buf, offset + 37)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 59 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.absolutePosition, this.bodyOrientation, this.movementStates })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.absolutePosition != null)`
- **ctor** `if(this.bodyOrientation != null)`
- **ctor** `if(this.movementStates != null)`
- **ctor** `if(obj instanceof MountMovement)`
- **method** `public MountMovement()`
- **method** `public MountMovement(@Nullable Position absolutePosition, @Nullable Direction bodyOrientation, @Nullable MovementStates movementStates)`
- **method** `public MountMovement(@Nonnull MountMovement other)`
- **method** `new MountMovement()`
- **method** `new MountMovement()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(24)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(22)`

