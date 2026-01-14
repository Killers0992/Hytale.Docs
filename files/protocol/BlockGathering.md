# protocol/BlockGathering.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BlockGathering.java`

## Types

### class `BlockGathering`

```java
public class BlockGathering
```

#### Fields

- `BlockBreaking breaking`  
  _public_
- `int breakingOffset`
- `int breakingOffsetSlot`
- `ValidationResult breakingResult`
- `BlockGathering copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `Harvesting harvest`  
  _public_
- `int harvestOffset`
- `int harvestOffsetSlot`
- `ValidationResult harvestResult`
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
- `BlockGathering obj`
- `return obj`
- `BlockGathering other`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int size`
- `return size`
- `SoftBlock soft`  
  _public_
- `int softOffset`
- `int softOffsetSlot`
- `ValidationResult softResult`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`
- `int varPos2`

#### Methods / Constructors

- **method** `public BlockGathering()`
- **method** `public BlockGathering(@Nullable BlockBreaking breaking, @Nullable Harvesting harvest, @Nullable SoftBlock soft)`
- **method** `public BlockGathering(@Nonnull BlockGathering other)`
- **method** `new BlockGathering()`
- **method** `new BlockGathering()`
- **method** `BlockGathering clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `BlockGathering deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **ctor** `deserialize(buf, varPos2)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for Breaking")`
- **ctor** `error("Offset out of bounds for Breaking")`
- **ctor** `error("Invalid offset for Harvest")`
- **ctor** `error("Offset out of bounds for Harvest")`
- **ctor** `error("Invalid offset for Soft")`
- **ctor** `error("Offset out of bounds for Soft")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `hash(new Object[] { this.breaking, this.harvest, this.soft })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.breaking != null)`
- **ctor** `if(this.harvest != null)`
- **ctor** `if(this.soft != null)`
- **ctor** `if(breakingOffset < 0)`
- **ctor** `if(harvestOffset < 0)`
- **ctor** `if(softOffset < 0)`
- **ctor** `if(obj instanceof BlockGathering)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(breakingOffsetSlot, -1)`
- **ctor** `setIntLE(harvestOffsetSlot, -1)`
- **ctor** `setIntLE(softOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

