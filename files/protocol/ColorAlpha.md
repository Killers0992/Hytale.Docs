# protocol/ColorAlpha.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ColorAlpha.java`

## Types

### class `ColorAlpha`

```java
public class ColorAlpha
```

#### Fields

- `byte alpha`  
  _public_
- `byte blue`  
  _public_
- `ColorAlpha copy`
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
- `ColorAlpha obj`
- `return obj`
- `ColorAlpha other`
- `byte red`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ColorAlpha clone()`  
  _public_
- **method** `public ColorAlpha()`
- **method** `public ColorAlpha(byte alpha, byte red, byte green, byte blue)`
- **method** `public ColorAlpha(@Nonnull ColorAlpha other)`
- **method** `new ColorAlpha()`
- **method** `new ColorAlpha()`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ColorAlpha deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **ctor** `getByte(offset + 0)`
- **ctor** `getByte(offset + 1)`
- **ctor** `getByte(offset + 2)`
- **ctor** `getByte(offset + 3)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ColorAlpha)`
- **ctor** `return(this.alpha == other.alpha && this.red == other.red && this.green == other.green && this.blue == other.blue)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.alpha)`
- **ctor** `writeByte(this.red)`
- **ctor** `writeByte(this.green)`
- **ctor** `writeByte(this.blue)`

