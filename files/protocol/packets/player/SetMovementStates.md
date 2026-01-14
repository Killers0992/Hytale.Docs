# protocol/packets/player/SetMovementStates.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/SetMovementStates.java`

## Types

### class `SetMovementStates`

```java
public class SetMovementStates implements Packet /* */
```

#### Fields

- `SetMovementStates copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `SavedMovementStates movementStates`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `SetMovementStates obj`
- `return obj`
- `SetMovementStates other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetMovementStates clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetMovementStates deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.movementStates, other.movementStates)`
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.movementStates })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.movementStates != null)`
- **ctor** `if(obj instanceof SetMovementStates)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `public SetMovementStates()`
- **method** `public SetMovementStates(@Nullable SavedMovementStates movementStates)`
- **method** `public SetMovementStates(@Nonnull SetMovementStates other)`
- **method** `new SetMovementStates()`
- **method** `new SetMovementStates()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(1)`

