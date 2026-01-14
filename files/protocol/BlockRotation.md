# protocol/BlockRotation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BlockRotation.java`

## Types

### class `BlockRotation`

```java
public class BlockRotation
```

#### Fields

- `BlockRotation copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BlockRotation obj`
- `return obj`
- `BlockRotation other`
- `Rotation rotationPitch`  
  _public_
- `Rotation rotationRoll`  
  _public_
- `Rotation rotationYaw`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BlockRotation(@Nonnull Rotation rotationYaw, @Nonnull Rotation rotationPitch, @Nonnull Rotation rotationRoll)`
- **method** `public BlockRotation(@Nonnull BlockRotation other)`
- **method** `new BlockRotation()`
- **method** `new BlockRotation()`
- **method** `public BlockRotation()`
- **method** `BlockRotation clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BlockRotation deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 3 bytes")`
- **ctor** `hash(new Object[] { this.rotationYaw, this.rotationPitch, this.rotationRoll })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BlockRotation)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_

