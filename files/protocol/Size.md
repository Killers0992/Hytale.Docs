# protocol/Size.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Size.java`

## Types

### class `Size`

```java
public class Size
```

#### Fields

- `Size copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int height`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Size obj`
- `return obj`
- `Size other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int width`  
  _public_

#### Methods / Constructors

- **method** `Size clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Size deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof Size)`
- **ctor** `return(this.width == other.width && this.height == other.height)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public Size()`
- **method** `public Size(int width, int height)`
- **method** `public Size(@Nonnull Size other)`
- **method** `new Size()`
- **method** `new Size()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.width)`
- **ctor** `writeIntLE(this.height)`

