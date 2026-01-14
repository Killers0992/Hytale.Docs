# protocol/HalfFloatPosition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/HalfFloatPosition.java`

## Types

### class `HalfFloatPosition`

```java
public class HalfFloatPosition
```

#### Fields

- `HalfFloatPosition copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `HalfFloatPosition obj`
- `return obj`
- `HalfFloatPosition other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `short x`  
  _public_
- `short y`  
  _public_
- `short z`  
  _public_

#### Methods / Constructors

- **method** `HalfFloatPosition clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `HalfFloatPosition deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `getShortLE(offset + 0)`
- **ctor** `getShortLE(offset + 2)`
- **ctor** `getShortLE(offset + 4)`
- **method** `public HalfFloatPosition()`
- **method** `public HalfFloatPosition(short x, short y, short z)`
- **method** `public HalfFloatPosition(@Nonnull HalfFloatPosition other)`
- **method** `new HalfFloatPosition()`
- **method** `new HalfFloatPosition()`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof HalfFloatPosition)`
- **ctor** `return(this.x == other.x && this.y == other.y && this.z == other.z)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeShortLE(this.x)`
- **ctor** `writeShortLE(this.y)`
- **ctor** `writeShortLE(this.z)`

