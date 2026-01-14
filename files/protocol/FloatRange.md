# protocol/FloatRange.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/FloatRange.java`

## Types

### class `FloatRange`

```java
public class FloatRange
```

#### Fields

- `FloatRange copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float inclusiveMax`  
  _public_
- `float inclusiveMin`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `FloatRange obj`
- `return obj`
- `FloatRange other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `FloatRange clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `FloatRange deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **method** `public FloatRange()`
- **method** `public FloatRange(float inclusiveMin, float inclusiveMax)`
- **method** `public FloatRange(@Nonnull FloatRange other)`
- **method** `new FloatRange()`
- **method** `new FloatRange()`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof FloatRange)`
- **ctor** `return(this.inclusiveMin == other.inclusiveMin && this.inclusiveMax == other.inclusiveMax)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.inclusiveMin)`
- **ctor** `writeFloatLE(this.inclusiveMax)`

