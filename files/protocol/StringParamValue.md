# protocol/StringParamValue.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/StringParamValue.java`

## Types

### class `StringParamValue`

```java
public class StringParamValue extends ParamValue /* */
```

#### Fields

- `StringParamValue copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `StringParamValue obj`
- `return obj`
- `StringParamValue other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `return true`
- `String value`  
  _public_
- `int valueLen`
- `int valueLen`
- `int valueVarLen`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `StringParamValue clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `StringParamValue deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.value, other.value)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid string length for Value")`
- **ctor** `error("Value exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Value")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `hash(new Object[] { this.value })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(valueLen < 0)`
- **ctor** `if(valueLen > 4096000)`
- **ctor** `if(obj instanceof StringParamValue)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Value", valueLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public StringParamValue()`
- **method** `public StringParamValue(@Nullable String value)`
- **method** `public StringParamValue(@Nonnull StringParamValue other)`
- **method** `new StringParamValue()`
- **method** `new StringParamValue()`
- **ctor** `stringSize(this.value)`
- **ctor** `stringTooLong("Value", valueLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.value, 4096000)`

