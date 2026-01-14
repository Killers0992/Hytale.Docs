# protocol/IntParamValue.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/IntParamValue.java`

## Types

### class `IntParamValue`

```java
public class IntParamValue extends ParamValue /* */
```

#### Fields

- `IntParamValue copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `IntParamValue obj`
- `return obj`
- `IntParamValue other`
- `int startPos`
- `return true`
- `int value`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `IntParamValue clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `IntParamValue deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof IntParamValue)`
- **method** `public IntParamValue()`
- **method** `public IntParamValue(int value)`
- **method** `public IntParamValue(@Nonnull IntParamValue other)`
- **method** `new IntParamValue()`
- **method** `new IntParamValue()`
- **ctor** `return(this.value == other.value)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.value)`
- **ctor** `writerIndex()`

