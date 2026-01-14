# protocol/ClampConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ClampConfig.java`

## Types

### class `ClampConfig`

```java
public class ClampConfig
```

#### Fields

- `ClampConfig copy`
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
- `boolean normalize`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `ClampConfig obj`
- `return obj`
- `ClampConfig other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public ClampConfig()`
- **method** `public ClampConfig(float min, float max, boolean normalize)`
- **method** `public ClampConfig(@Nonnull ClampConfig other)`
- **method** `new ClampConfig()`
- **method** `new ClampConfig()`
- **method** `ClampConfig clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ClampConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ClampConfig)`
- **ctor** `return(this.min == other.min && this.max == other.max && this.normalize == other.normalize)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.normalize ? 1 : 0)`
- **ctor** `writeFloatLE(this.min)`
- **ctor** `writeFloatLE(this.max)`

