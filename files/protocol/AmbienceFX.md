# protocol/AmbienceFX.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AmbienceFX.java`

## Types

### class `AmbienceFX`

```java
public class AmbienceFX
```

#### Fields

- `AmbienceFXAmbientBed ambientBed`  
  _public_
- `int ambientBedOffset`
- `int ambientBedOffsetSlot`
- `ValidationResult ambientBedResult`
- `int arrLen`
- `< arrLen`
- `int arrLen`
- `int audioCategoryIndex`  
  _public_
- `int[] blockedAmbienceFxIndices`  
  _public_
- `int blockedAmbienceFxIndicesCount`
- `< blockedAmbienceFxIndicesCount`
- `int blockedAmbienceFxIndicesCount`
- `int blockedAmbienceFxIndicesOffset`
- `int blockedAmbienceFxIndicesOffsetSlot`
- `AmbienceFXConditions conditions`  
  _public_
- `int conditionsOffset`
- `int conditionsOffsetSlot`
- `ValidationResult conditionsResult`
- `AmbienceFX copy`
- `return copy`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `int fieldOffset5`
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
- `AmbienceFXMusic music`  
  _public_
- `int musicOffset`
- `int musicOffsetSlot`
- `ValidationResult musicResult`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `AmbienceFX obj`
- `return obj`
- `AmbienceFX other`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `int pos4`
- `int pos5`
- `int priority`  
  _public_
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `AmbienceFXSoundEffect soundEffect`  
  _public_
- `AmbienceFXSound[] sounds`  
  _public_
- `int soundsCount`
- `< soundsCount`
- `int soundsCount`
- `int soundsOffset`
- `int soundsOffsetSlot`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`
- `int varPos4`
- `int varPos5`

#### Methods / Constructors

- **method** `public AmbienceFX(@Nullable String id, @Nullable AmbienceFXConditions conditions, @Nullable AmbienceFXSound[] sounds, @Nullable AmbienceFXMusic music, @Nullable AmbienceFXAmbientBed ambientBed, @Nullable AmbienceFXSoundEffect soundEffect, int priority, @Nullable int[] blockedAmbienceFxIndices, int audioCategoryIndex)`
- **method** `public AmbienceFX()`
- **method** `public AmbienceFX(@Nonnull AmbienceFX other)`
- **method** `new AmbienceFX()`
- **method** `new AmbienceFX()`
- **ctor** `arrayTooLong("Sounds", soundsCount, 4096000)`
- **ctor** `arrayTooLong("BlockedAmbienceFxIndices", blockedAmbienceFxIndicesCount, 4096000)`
- **ctor** `arrayTooLong("Sounds", this.sounds.length, 4096000)`
- **ctor** `arrayTooLong("BlockedAmbienceFxIndices", this.blockedAmbienceFxIndices.length, 4096000)`
- **method** `AmbienceFX clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buf, pos3)`
- **ctor** `computeBytesConsumed(buf, pos4)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `AmbienceFX deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, varPos1)`
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, varPos3)`
- **ctor** `deserialize(buf, varPos4)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 42 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Conditions")`
- **ctor** `error("Offset out of bounds for Conditions")`
- **ctor** `error("Invalid offset for Sounds")`
- **ctor** `error("Offset out of bounds for Sounds")`
- **ctor** `error("Invalid array count for Sounds")`
- **ctor** `error("Sounds exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Sounds")`
- **ctor** `error("Invalid offset for Music")`
- **ctor** `error("Offset out of bounds for Music")`
- **ctor** `error("Invalid offset for AmbientBed")`
- **ctor** `error("Offset out of bounds for AmbientBed")`
- **ctor** `error("Invalid offset for BlockedAmbienceFxIndices")`
- **ctor** `error("Offset out of bounds for BlockedAmbienceFxIndices")`
- **ctor** `error("Invalid array count for BlockedAmbienceFxIndices")`
- **ctor** `error("BlockedAmbienceFxIndices exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading BlockedAmbienceFxIndices")`
- **ctor** `for(int i = 0; i < soundsCount; i++)`
- **ctor** `for(int i = 0; i < blockedAmbienceFxIndicesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 30)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `getIntLE(varPos5 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 30)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 30)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.id)`
- **ctor** `hashCode(this.conditions)`
- **ctor** `hashCode(this.music)`
- **ctor** `hashCode(this.ambientBed)`
- **ctor** `hashCode(this.soundEffect)`
- **ctor** `hashCode(this.priority)`
- **ctor** `hashCode(this.blockedAmbienceFxIndices)`
- **ctor** `hashCode(this.audioCategoryIndex)`
- **ctor** `if(this.soundEffect != null)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.conditions != null)`
- **ctor** `if(this.sounds != null)`
- **ctor** `if(this.music != null)`
- **ctor** `if(this.ambientBed != null)`
- **ctor** `if(this.blockedAmbienceFxIndices != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(conditionsOffset < 0)`
- **ctor** `if(soundsOffset < 0)`
- **ctor** `if(soundsCount < 0)`
- **ctor** `if(soundsCount > 4096000)`
- **ctor** `if(musicOffset < 0)`
- **ctor** `if(ambientBedOffset < 0)`
- **ctor** `if(blockedAmbienceFxIndicesOffset < 0)`
- **ctor** `if(blockedAmbienceFxIndicesCount < 0)`
- **ctor** `if(blockedAmbienceFxIndicesCount > 4096000)`
- **ctor** `if(obj instanceof AmbienceFX)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, varPos5)`
- **ctor** `length(buf, pos2)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Sounds", soundsCount)`
- **ctor** `negativeLength("BlockedAmbienceFxIndices", blockedAmbienceFxIndicesCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos5)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos5)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(conditionsOffsetSlot, -1)`
- **ctor** `setIntLE(soundsOffsetSlot, -1)`
- **ctor** `setIntLE(musicOffsetSlot, -1)`
- **ctor** `setIntLE(ambientBedOffsetSlot, -1)`
- **ctor** `setIntLE(blockedAmbienceFxIndicesOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.sounds.length)`
- **ctor** `write(buf, this.blockedAmbienceFxIndices.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.priority)`
- **ctor** `writeIntLE(this.audioCategoryIndex)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(item)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeZero(9)`

