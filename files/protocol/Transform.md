# protocol/Transform.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Transform.java`

## Types

### class `Transform`

```java
public class Transform
```

#### Fields

- `Transform copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `Transform obj`
- `return obj`
- `Direction orientation`  
  _public_
- `Transform other`
- `Position position`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `Transform clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Transform deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 25)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 37 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `hash(new Object[] { this.position, this.orientation })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.position != null)`
- **ctor** `if(this.orientation != null)`
- **ctor** `if(obj instanceof Transform)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `public Transform()`
- **method** `public Transform(@Nullable Position position, @Nullable Direction orientation)`
- **method** `public Transform(@Nonnull Transform other)`
- **method** `new Transform()`
- **method** `new Transform()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(24)`
- **ctor** `writeZero(12)`

