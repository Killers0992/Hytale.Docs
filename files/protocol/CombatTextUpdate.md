# protocol/CombatTextUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/CombatTextUpdate.java`

## Types

### class `CombatTextUpdate`

```java
public class CombatTextUpdate
```

#### Fields

- `CombatTextUpdate copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float hitAngleDeg`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `CombatTextUpdate obj`
- `return obj`
- `CombatTextUpdate other`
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

- **method** `CombatTextUpdate clone()`  
  _public_
- **method** `public CombatTextUpdate()`
- **method** `public CombatTextUpdate(float hitAngleDeg, @Nullable String text)`
- **method** `public CombatTextUpdate(@Nonnull CombatTextUpdate other)`
- **method** `new CombatTextUpdate()`
- **method** `new CombatTextUpdate()`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `CombatTextUpdate deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid string length for Text")`
- **ctor** `error("Text exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Text")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(textLen < 0)`
- **ctor** `if(textLen > 4096000)`
- **ctor** `if(obj instanceof CombatTextUpdate)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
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
- **ctor** `writeFloatLE(this.hitAngleDeg)`
- **ctor** `writeVarString(buf, this.text, 4096000)`

