# protocol/BoolParamValue.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BoolParamValue.java`

## Types

### class `BoolParamValue`

```java
public class BoolParamValue extends ParamValue /* */
```

#### Fields

- `BoolParamValue copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BoolParamValue obj`
- `return obj`
- `BoolParamValue other`
- `int startPos`
- `return true`
- `boolean value`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BoolParamValue()`
- **method** `public BoolParamValue(boolean value)`
- **method** `public BoolParamValue(@Nonnull BoolParamValue other)`
- **method** `new BoolParamValue()`
- **method** `new BoolParamValue()`
- **method** `BoolParamValue clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BoolParamValue deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BoolParamValue)`
- **ctor** `return(this.value == other.value)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.value ? 1 : 0)`
- **ctor** `writerIndex()`

