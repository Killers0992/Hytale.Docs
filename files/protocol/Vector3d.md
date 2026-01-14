# protocol/Vector3d.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Vector3d.java`

## Types

### class `Vector3d`

```java
public class Vector3d
```

#### Fields

- `Vector3d copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Vector3d obj`
- `return obj`
- `Vector3d other`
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

- **method** `Vector3d clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Vector3d deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 24 bytes")`
- **ctor** `getDoubleLE(offset + 0)`
- **ctor** `getDoubleLE(offset + 8)`
- **ctor** `getDoubleLE(offset + 16)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof Vector3d)`
- **ctor** `return(this.x == other.x && this.y == other.y && this.z == other.z)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **method** `public Vector3d()`
- **method** `public Vector3d(double x, double y, double z)`
- **method** `public Vector3d(@Nonnull Vector3d other)`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **ctor** `writeDoubleLE(this.x)`
- **ctor** `writeDoubleLE(this.y)`
- **ctor** `writeDoubleLE(this.z)`

