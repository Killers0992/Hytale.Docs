# protocol/Rangef.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Rangef.java`

## Types

### class `Rangef`

```java
public class Rangef
```

#### Fields

- `Rangef copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float max`  
  _public_
- `int MAX_SIZE`  
  _final_
- `float min`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Rangef obj`
- `return obj`
- `Rangef other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `Rangef clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Rangef deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof Rangef)`
- **method** `public Rangef()`
- **method** `public Rangef(float min, float max)`
- **method** `public Rangef(@Nonnull Rangef other)`
- **method** `new Rangef()`
- **method** `new Rangef()`
- **ctor** `return(this.min == other.min && this.max == other.max)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.min)`
- **ctor** `writeFloatLE(this.max)`

