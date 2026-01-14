# protocol/Position.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Position.java`

## Types

### class `Position`

```java
public class Position
```

#### Fields

- `Position copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Position obj`
- `return obj`
- `Position other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `double x`  
  _public_
- `double y`  
  _public_
- `double z`  
  _public_

#### Methods / Constructors

- **method** `Position clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Position deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 24 bytes")`
- **ctor** `getDoubleLE(offset + 0)`
- **ctor** `getDoubleLE(offset + 8)`
- **ctor** `getDoubleLE(offset + 16)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof Position)`
- **method** `public Position()`
- **method** `public Position(double x, double y, double z)`
- **method** `public Position(@Nonnull Position other)`
- **method** `new Position()`
- **method** `new Position()`
- **ctor** `return(this.x == other.x && this.y == other.y && this.z == other.z)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeDoubleLE(this.x)`
- **ctor** `writeDoubleLE(this.y)`
- **ctor** `writeDoubleLE(this.z)`

