# protocol/NearFar.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/NearFar.java`

## Types

### class `NearFar`

```java
public class NearFar
```

#### Fields

- `NearFar copy`
- `return copy`
- `return false`
- `float far`  
  _public_
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `float near`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `NearFar obj`
- `return obj`
- `NearFar other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `NearFar clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `NearFar deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof NearFar)`
- **method** `public NearFar()`
- **method** `public NearFar(float near, float far)`
- **method** `public NearFar(@Nonnull NearFar other)`
- **method** `new NearFar()`
- **method** `new NearFar()`
- **ctor** `return(this.near == other.near && this.far == other.far)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.near)`
- **ctor** `writeFloatLE(this.far)`

