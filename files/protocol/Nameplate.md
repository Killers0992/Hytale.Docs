# protocol/Nameplate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Nameplate.java`

## Types

### class `Nameplate`

```java
public class Nameplate
```

#### Fields

- `Nameplate copy`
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
- `Nameplate obj`
- `return obj`
- `Nameplate other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `String text`  
  _public_
- `int textLen`
- `int textLen`
- `int textVarLen`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `Nameplate clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Nameplate deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.text, other.text)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid string length for Text")`
- **ctor** `error("Text exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Text")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `hash(new Object[] { this.text })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(textLen < 0)`
- **ctor** `if(textLen > 4096000)`
- **ctor** `if(obj instanceof Nameplate)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **method** `public Nameplate()`
- **method** `public Nameplate(@Nullable String text)`
- **method** `public Nameplate(@Nonnull Nameplate other)`
- **method** `new Nameplate()`
- **method** `new Nameplate()`
- **ctor** `negativeLength("Text", textLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.text)`
- **ctor** `stringTooLong("Text", textLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, this.text, 4096000)`

