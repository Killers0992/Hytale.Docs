# protocol/BlockSoundSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BlockSoundSet.java`

## Types

### class `BlockSoundSet`

```java
public class BlockSoundSet
```

#### Fields

- `BlockSoundSet copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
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
- `BlockSoundEvent key`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `FloatRange moveInRepeatRange`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `BlockSoundSet obj`
- `return obj`
- `BlockSoundSet other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int size`
- `return size`
- `int sl`
- `Integer> soundEventIndices`
- `int soundEventIndicesCount`
- `< soundEventIndicesCount`
- `int soundEventIndicesCount`
- `< soundEventIndicesCount`
- `int soundEventIndicesOffset`
- `int soundEventIndicesOffsetSlot`
- `int startPos`
- `return true`
- `int val`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `public BlockSoundSet(@Nullable String id, @Nullable Map<BlockSoundEvent, Integer> soundEventIndices, @Nullable FloatRange moveInRepeatRange)`
- **method** `public BlockSoundSet()`
- **method** `public BlockSoundSet(@Nonnull BlockSoundSet other)`
- **method** `new BlockSoundSet()`
- **method** `new BlockSoundSet()`
- **method** `BlockSoundSet clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BlockSoundSet deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `dictionaryTooLarge("SoundEventIndices", soundEventIndicesCount, 4096000)`
- **ctor** `duplicateKey("soundEventIndices", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 17 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for SoundEventIndices")`
- **ctor** `error("Offset out of bounds for SoundEventIndices")`
- **ctor** `error("Invalid dictionary count for SoundEventIndices")`
- **ctor** `error("SoundEventIndices exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `for(int i = 0; i < soundEventIndicesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < soundEventIndicesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(dictPos)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `hash(new Object[] { this.id, this.soundEventIndices, this.moveInRepeatRange })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.moveInRepeatRange != null)`
- **ctor** `if(this.id != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(soundEventIndicesOffset < 0)`
- **ctor** `if(soundEventIndicesCount < 0)`
- **ctor** `if(soundEventIndicesCount > 4096000)`
- **ctor** `if(obj instanceof BlockSoundSet)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("SoundEventIndices", soundEventIndicesCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(soundEventIndicesOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeZero(8)`

