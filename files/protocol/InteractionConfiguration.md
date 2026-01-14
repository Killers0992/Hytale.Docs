# protocol/InteractionConfiguration.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/InteractionConfiguration.java`

## Types

### class `InteractionConfiguration`

```java
public class InteractionConfiguration
```

#### Fields

- `boolean allEntities`  
  _public_
- `InteractionConfiguration copy`
- `return copy`
- `boolean debugOutlines`  
  _public_
- `int dictLen`
- `< dictLen`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `int dictPos`
- `boolean displayOutlines`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `GameMode key`
- `InteractionType key`
- `InteractionPriority> m`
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
- `InteractionConfiguration obj`
- `return obj`
- `InteractionConfiguration other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `InteractionPriority> priorities`
- `int prioritiesCount`
- `< prioritiesCount`
- `int prioritiesCount`
- `< prioritiesCount`
- `int prioritiesOffset`
- `int prioritiesOffsetSlot`
- `int prioritiesSize`
- `int size`
- `return size`
- `int startPos`
- `return true`
- `Float> useDistance`
- `int useDistanceCount`
- `< useDistanceCount`
- `int useDistanceCount`
- `< useDistanceCount`
- `int useDistanceOffset`
- `int useDistanceOffsetSlot`
- `float val`
- `InteractionPriority val`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `InteractionConfiguration clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `InteractionConfiguration deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("UseDistance", useDistanceCount, 4096000)`
- **ctor** `dictionaryTooLarge("Priorities", prioritiesCount, 4096000)`
- **ctor** `duplicateKey("useDistance", key)`
- **ctor** `duplicateKey("priorities", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 12 bytes")`
- **ctor** `error("Invalid offset for UseDistance")`
- **ctor** `error("Offset out of bounds for UseDistance")`
- **ctor** `error("Invalid dictionary count for UseDistance")`
- **ctor** `error("UseDistance exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `error("Invalid offset for Priorities")`
- **ctor** `error("Offset out of bounds for Priorities")`
- **ctor** `error("Invalid dictionary count for Priorities")`
- **ctor** `error("Priorities exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < useDistanceCount; i++)`
- **ctor** `for(int i = 0; i < prioritiesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < useDistanceCount; i++)`
- **ctor** `for(int i = 0; i < prioritiesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(dictPos)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.priorities != null)`
- **ctor** `if(useDistanceOffset < 0)`
- **ctor** `if(useDistanceCount < 0)`
- **ctor** `if(useDistanceCount > 4096000)`
- **ctor** `if(prioritiesOffset < 0)`
- **ctor** `if(prioritiesCount < 0)`
- **ctor** `if(prioritiesCount > 4096000)`
- **ctor** `if(this.priorities != null)`
- **ctor** `if(obj instanceof InteractionConfiguration)`
- **method** `public InteractionConfiguration(boolean displayOutlines, boolean debugOutlines, @Nullable Map<GameMode, Float> useDistance, boolean allEntities, @Nullable Map<InteractionType, InteractionPriority> priorities)`
- **method** `public InteractionConfiguration(@Nonnull InteractionConfiguration other)`
- **method** `new InteractionConfiguration()`
- **method** `new InteractionConfiguration()`
- **method** `public InteractionConfiguration()`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("UseDistance", useDistanceCount)`
- **ctor** `negativeLength("Priorities", prioritiesCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(useDistanceOffsetSlot, -1)`
- **ctor** `setIntLE(prioritiesOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.displayOutlines ? 1 : 0)`
- **ctor** `writeByte(this.debugOutlines ? 1 : 0)`
- **ctor** `writeByte(this.allEntities ? 1 : 0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

