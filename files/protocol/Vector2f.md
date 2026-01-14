# protocol/Vector2f.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Vector2f.java`

## Types

### class `Vector2f`

```java
public class Vector2f
```

#### Fields

- `Vector2f copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Vector2f obj`
- `return obj`
- `Vector2f other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `float x`  
  _public_
- `float y`  
  _public_

#### Methods / Constructors

- **method** `Vector2f clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Vector2f deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof Vector2f)`
- **ctor** `return(this.x == other.x && this.y == other.y)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **method** `public Vector2f()`
- **method** `public Vector2f(float x, float y)`
- **method** `public Vector2f(@Nonnull Vector2f other)`
- **method** `new Vector2f()`
- **method** `new Vector2f()`
- **ctor** `writeFloatLE(this.x)`
- **ctor** `writeFloatLE(this.y)`

