# protocol/Vector3f.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Vector3f.java`

## Types

### class `Vector3f`

```java
public class Vector3f
```

#### Fields

- `Vector3f copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Vector3f obj`
- `return obj`
- `Vector3f other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `float x`  
  _public_
- `float y`  
  _public_
- `float z`  
  _public_

#### Methods / Constructors

- **method** `Vector3f clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Vector3f deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 12 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof Vector3f)`
- **ctor** `return(this.x == other.x && this.y == other.y && this.z == other.z)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **method** `public Vector3f()`
- **method** `public Vector3f(float x, float y, float z)`
- **method** `public Vector3f(@Nonnull Vector3f other)`
- **method** `new Vector3f()`
- **method** `new Vector3f()`
- **ctor** `writeFloatLE(this.x)`
- **ctor** `writeFloatLE(this.y)`
- **ctor** `writeFloatLE(this.z)`

