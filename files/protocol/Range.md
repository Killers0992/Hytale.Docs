# protocol/Range.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Range.java`

## Types

### class `Range`

```java
public class Range
```

#### Fields

- `Range copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int max`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int min`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Range obj`
- `return obj`
- `Range other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `Range clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Range deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof Range)`
- **method** `public Range()`
- **method** `public Range(int min, int max)`
- **method** `public Range(@Nonnull Range other)`
- **method** `new Range()`
- **method** `new Range()`
- **ctor** `return(this.min == other.min && this.max == other.max)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.min)`
- **ctor** `writeIntLE(this.max)`

