# protocol/TagPattern.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/TagPattern.java`

## Types

### class `TagPattern`

```java
public class TagPattern
```

#### Fields

- `int arrLen`
- `< arrLen`
- `TagPattern copy`
- `return copy`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `TagPattern not`  
  _public_
- `int notOffset`
- `int notOffsetSlot`
- `ValidationResult notResult`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `TagPattern obj`
- `return obj`
- `TagPattern[] operands`  
  _public_
- `int operandsCount`
- `< operandsCount`
- `int operandsCount`
- `< operandsCount`
- `int operandsOffset`
- `int operandsOffsetSlot`
- `int operandsSize`
- `TagPattern other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `int startPos`
- `ValidationResult structResult`
- `int tagIndex`  
  _public_
- `return true`
- `TagPatternType type`  
  _public_
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("Operands", operandsCount, 4096000)`
- **ctor** `arrayTooLong("Operands", this.operands.length, 4096000)`
- **method** `TagPattern clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `TagPattern deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, varPos1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 14 bytes")`
- **ctor** `error("Invalid offset for Operands")`
- **ctor** `error("Offset out of bounds for Operands")`
- **ctor** `error("Invalid array count for Operands")`
- **ctor** `error("Operands exceeds max length 4096000")`
- **ctor** `error("Invalid offset for Not")`
- **ctor** `error("Offset out of bounds for Not")`
- **ctor** `for(int i = 0; i < operandsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < operandsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.type)`
- **ctor** `hashCode(this.tagIndex)`
- **ctor** `hashCode(this.not)`
- **ctor** `if(this.operands != null)`
- **ctor** `if(this.not != null)`
- **ctor** `if(this.operands != null)`
- **ctor** `if(operandsOffset < 0)`
- **ctor** `if(operandsCount < 0)`
- **ctor** `if(operandsCount > 4096000)`
- **ctor** `if(notOffset < 0)`
- **ctor** `if(obj instanceof TagPattern)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Operands", operandsCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(operandsOffsetSlot, -1)`
- **ctor** `setIntLE(notOffsetSlot, -1)`
- **method** `public TagPattern(@Nonnull TagPatternType type, int tagIndex, @Nullable TagPattern[] operands, @Nullable TagPattern not)`
- **method** `public TagPattern(@Nonnull TagPattern other)`
- **method** `new TagPattern()`
- **method** `new TagPattern()`
- **method** `public TagPattern()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.operands.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.tagIndex)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

