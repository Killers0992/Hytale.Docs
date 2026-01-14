# protocol/LongParamValue.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/LongParamValue.java`

## Types

### class `LongParamValue`

```java
public class LongParamValue extends ParamValue /* */
```

#### Fields

- `LongParamValue copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `LongParamValue obj`
- `return obj`
- `LongParamValue other`
- `int startPos`
- `return true`
- `long value`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `LongParamValue clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `LongParamValue deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `getLongLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof LongParamValue)`
- **method** `public LongParamValue()`
- **method** `public LongParamValue(long value)`
- **method** `public LongParamValue(@Nonnull LongParamValue other)`
- **method** `new LongParamValue()`
- **method** `new LongParamValue()`
- **ctor** `return(this.value == other.value)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeLongLE(this.value)`
- **ctor** `writerIndex()`

