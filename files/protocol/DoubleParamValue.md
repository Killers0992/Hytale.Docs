# protocol/DoubleParamValue.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/DoubleParamValue.java`

## Types

### class `DoubleParamValue`

```java
public class DoubleParamValue extends ParamValue /* */
```

#### Fields

- `DoubleParamValue copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `DoubleParamValue obj`
- `return obj`
- `DoubleParamValue other`
- `int startPos`
- `return true`
- `double value`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `DoubleParamValue clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `DoubleParamValue deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `public DoubleParamValue()`
- **method** `public DoubleParamValue(double value)`
- **method** `public DoubleParamValue(@Nonnull DoubleParamValue other)`
- **method** `new DoubleParamValue()`
- **method** `new DoubleParamValue()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `getDoubleLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof DoubleParamValue)`
- **ctor** `return(this.value == other.value)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeDoubleLE(this.value)`
- **ctor** `writerIndex()`

