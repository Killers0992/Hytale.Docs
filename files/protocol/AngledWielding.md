# protocol/AngledWielding.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AngledWielding.java`

## Types

### class `AngledWielding`

```java
public class AngledWielding
```

#### Fields

- `float angleDistanceRad`  
  _public_
- `float angleRad`  
  _public_
- `AngledWielding copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean hasModifiers`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `AngledWielding obj`
- `return obj`
- `AngledWielding other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AngledWielding()`
- **method** `public AngledWielding(float angleRad, float angleDistanceRad, boolean hasModifiers)`
- **method** `public AngledWielding(@Nonnull AngledWielding other)`
- **method** `new AngledWielding()`
- **method** `new AngledWielding()`
- **method** `AngledWielding clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AngledWielding deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof AngledWielding)`
- **ctor** `return(this.angleRad == other.angleRad && this.angleDistanceRad == other.angleDistanceRad && this.hasModifiers == other.hasModifiers)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.hasModifiers ? 1 : 0)`
- **ctor** `writeFloatLE(this.angleRad)`
- **ctor** `writeFloatLE(this.angleDistanceRad)`

