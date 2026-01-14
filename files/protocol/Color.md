# protocol/Color.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Color.java`

## Types

### class `Color`

```java
public class Color
```

#### Fields

- `byte blue`  
  _public_
- `Color copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `byte green`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Color obj`
- `return obj`
- `Color other`
- `byte red`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `Color clone()`  
  _public_
- **method** `public Color()`
- **method** `public Color(byte red, byte green, byte blue)`
- **method** `public Color(@Nonnull Color other)`
- **method** `new Color()`
- **method** `new Color()`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Color deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 3 bytes")`
- **ctor** `getByte(offset + 0)`
- **ctor** `getByte(offset + 1)`
- **ctor** `getByte(offset + 2)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof Color)`
- **ctor** `return(this.red == other.red && this.green == other.green && this.blue == other.blue)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.red)`
- **ctor** `writeByte(this.green)`
- **ctor** `writeByte(this.blue)`

