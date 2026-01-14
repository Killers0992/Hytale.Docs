# protocol/Direction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Direction.java`

## Types

### class `Direction`

```java
public class Direction
```

#### Fields

- `Direction copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Direction obj`
- `return obj`
- `Direction other`
- `float pitch`  
  _public_
- `float roll`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `float yaw`  
  _public_

#### Methods / Constructors

- **method** `Direction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Direction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `public Direction()`
- **method** `public Direction(float yaw, float pitch, float roll)`
- **method** `public Direction(@Nonnull Direction other)`
- **method** `new Direction()`
- **method** `new Direction()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 12 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof Direction)`
- **ctor** `return(this.yaw == other.yaw && this.pitch == other.pitch && this.roll == other.roll)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.yaw)`
- **ctor** `writeFloatLE(this.pitch)`
- **ctor** `writeFloatLE(this.roll)`

