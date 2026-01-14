# protocol/BenchRequirement.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BenchRequirement.java`

## Types

### class `BenchRequirement`

```java
public class BenchRequirement
```

#### Fields

- `int arrLen`
- `< arrLen`
- `String[] categories`  
  _public_
- `int categoriesCount`
- `< categoriesCount`
- `int categoriesCount`
- `< categoriesCount`
- `int categoriesOffset`
- `int categoriesOffsetSlot`
- `int categoriesSize`
- `BenchRequirement copy`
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
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `BenchRequirement obj`
- `return obj`
- `BenchRequirement other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int requiredTierLevel`  
  _public_
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `int strLen`
- `int strLen`
- `int strVarLen`
- `return true`
- `BenchType type`  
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

- **ctor** `arrayTooLong("Categories", categoriesCount, 4096000)`
- **ctor** `arrayTooLong("Categories", this.categories.length, 4096000)`
- **method** `public BenchRequirement(@Nonnull BenchType type, @Nullable String id, @Nullable String[] categories, int requiredTierLevel)`
- **method** `public BenchRequirement(@Nonnull BenchRequirement other)`
- **method** `new BenchRequirement()`
- **method** `new BenchRequirement()`
- **method** `public BenchRequirement()`
- **method** `BenchRequirement clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BenchRequirement deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 14 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Categories")`
- **ctor** `error("Offset out of bounds for Categories")`
- **ctor** `error("Invalid array count for Categories")`
- **ctor** `error("Categories exceeds max length 4096000")`
- **ctor** `error("Invalid string length in Categories")`
- **ctor** `error("Buffer overflow reading string in Categories")`
- **ctor** `for(int i = 0; i < categoriesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < categoriesCount; i++)`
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
- **ctor** `hashCode(this.id)`
- **ctor** `hashCode(this.requiredTierLevel)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.categories != null)`
- **ctor** `if(this.categories != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(categoriesOffset < 0)`
- **ctor** `if(categoriesCount < 0)`
- **ctor** `if(categoriesCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(obj instanceof BenchRequirement)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Categories", categoriesCount)`
- **ctor** `negativeLength("categories[" + i + "]", strLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, elemPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(categoriesOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **ctor** `stringTooLong("categories[" + i + "]", strLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.categories.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.requiredTierLevel)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeVarString(buf, item, 4096000)`

