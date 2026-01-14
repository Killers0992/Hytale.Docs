# protocol/MovementEffects.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/MovementEffects.java`

## Types

### class `MovementEffects`

```java
public class MovementEffects
```

#### Fields

- `MovementEffects copy`
- `return copy`
- `boolean disableBackward`  
  _public_
- `boolean disableCrouch`  
  _public_
- `boolean disableForward`  
  _public_
- `boolean disableJump`  
  _public_
- `boolean disableLeft`  
  _public_
- `boolean disableRight`  
  _public_
- `boolean disableSprint`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `MovementEffects obj`
- `return obj`
- `MovementEffects other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `MovementEffects clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `MovementEffects deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 7 bytes")`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof MovementEffects)`
- **method** `public MovementEffects()`
- **method** `public MovementEffects(boolean disableForward, boolean disableBackward, boolean disableLeft, boolean disableRight, boolean disableSprint, boolean disableJump, boolean disableCrouch)`
- **method** `public MovementEffects(@Nonnull MovementEffects other)`
- **method** `new MovementEffects()`
- **method** `new MovementEffects()`
- **ctor** `return(this.disableForward == other.disableForward && this.disableBackward == other.disableBackward && this.disableLeft == other.disableLeft && this.disableRight == other.disableRight && this.disableSprint == other.disableSprint && this.disableJump == other.disableJump && this.disableCrouch == other.disableCrouch)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.disableForward ? 1 : 0)`
- **ctor** `writeByte(this.disableBackward ? 1 : 0)`
- **ctor** `writeByte(this.disableLeft ? 1 : 0)`
- **ctor** `writeByte(this.disableRight ? 1 : 0)`
- **ctor** `writeByte(this.disableSprint ? 1 : 0)`
- **ctor** `writeByte(this.disableJump ? 1 : 0)`
- **ctor** `writeByte(this.disableCrouch ? 1 : 0)`

