# protocol/ColorLight.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ColorLight.java`

## Types

### class `ColorLight`

```java
public class ColorLight
```

#### Fields

- `byte blue`  
  _public_
- `ColorLight copy`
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
- `ColorLight obj`
- `return obj`
- `ColorLight other`
- `byte radius`  
  _public_
- `byte red`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ColorLight clone()`  
  _public_
- **method** `public ColorLight()`
- **method** `public ColorLight(byte radius, byte red, byte green, byte blue)`
- **method** `public ColorLight(@Nonnull ColorLight other)`
- **method** `new ColorLight()`
- **method** `new ColorLight()`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ColorLight deserialize(@Nonnull ByteBuf buf, int offset)`  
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
- **ctor** `if(obj instanceof ColorLight)`
- **ctor** `return(this.radius == other.radius && this.red == other.red && this.green == other.green && this.blue == other.blue)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.radius)`
- **ctor** `writeByte(this.red)`
- **ctor** `writeByte(this.green)`
- **ctor** `writeByte(this.blue)`

