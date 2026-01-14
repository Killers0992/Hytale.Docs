# protocol/Vector2i.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Vector2i.java`

## Types

### class `Vector2i`

```java
public class Vector2i
```

#### Fields

- `Vector2i copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Vector2i obj`
- `return obj`
- `Vector2i other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int x`  
  _public_
- `int y`  
  _public_

#### Methods / Constructors

- **method** `Vector2i clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Vector2i deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof Vector2i)`
- **ctor** `return(this.x == other.x && this.y == other.y)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **method** `public Vector2i()`
- **method** `public Vector2i(int x, int y)`
- **method** `public Vector2i(@Nonnull Vector2i other)`
- **method** `new Vector2i()`
- **method** `new Vector2i()`
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.y)`

