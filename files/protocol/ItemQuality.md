# protocol/ItemQuality.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemQuality.java`

## Types

### class `ItemQuality`

```java
public class ItemQuality
```

#### Fields

- `String blockSlotTexture`  
  _public_
- `int blockSlotTextureLen`
- `int blockSlotTextureLen`
- `int blockSlotTextureOffset`
- `int blockSlotTextureOffsetSlot`
- `ItemQuality copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `int fieldOffset5`
- `int fieldOffset6`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean hideFromSearch`  
  _public_
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `String itemTooltipArrowTexture`  
  _public_
- `int itemTooltipArrowTextureLen`
- `int itemTooltipArrowTextureLen`
- `int itemTooltipArrowTextureOffset`
- `int itemTooltipArrowTextureOffsetSlot`
- `String itemTooltipTexture`  
  _public_
- `int itemTooltipTextureLen`
- `int itemTooltipTextureLen`
- `int itemTooltipTextureOffset`
- `int itemTooltipTextureOffsetSlot`
- `String localizationKey`  
  _public_
- `int localizationKeyLen`
- `int localizationKeyLen`
- `int localizationKeyOffset`
- `int localizationKeyOffsetSlot`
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
- `ItemQuality obj`
- `return obj`
- `ItemQuality other`
- `int pos`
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
- `int pos6`
- `boolean renderSpecialSlot`  
  _public_
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
- `String slotTexture`  
  _public_
- `int slotTextureLen`
- `int slotTextureLen`
- `int slotTextureOffset`
- `int slotTextureOffsetSlot`
- `String specialSlotTexture`  
  _public_
- `int specialSlotTextureLen`
- `int specialSlotTextureLen`
- `int specialSlotTextureOffset`
- `int specialSlotTextureOffsetSlot`
- `int startPos`
- `Color textColor`  
  _public_
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`
- `int varPos4`
- `int varPos5`
- `int varPos6`
- `boolean visibleQualityLabel`  
  _public_

#### Methods / Constructors

- **method** `ItemQuality clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ItemQuality deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 35 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for ItemTooltipTexture")`
- **ctor** `error("Offset out of bounds for ItemTooltipTexture")`
- **ctor** `error("Invalid string length for ItemTooltipTexture")`
- **ctor** `error("ItemTooltipTexture exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ItemTooltipTexture")`
- **ctor** `error("Invalid offset for ItemTooltipArrowTexture")`
- **ctor** `error("Offset out of bounds for ItemTooltipArrowTexture")`
- **ctor** `error("Invalid string length for ItemTooltipArrowTexture")`
- **ctor** `error("ItemTooltipArrowTexture exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ItemTooltipArrowTexture")`
- **ctor** `error("Invalid offset for SlotTexture")`
- **ctor** `error("Offset out of bounds for SlotTexture")`
- **ctor** `error("Invalid string length for SlotTexture")`
- **ctor** `error("SlotTexture exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading SlotTexture")`
- **ctor** `error("Invalid offset for BlockSlotTexture")`
- **ctor** `error("Offset out of bounds for BlockSlotTexture")`
- **ctor** `error("Invalid string length for BlockSlotTexture")`
- **ctor** `error("BlockSlotTexture exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading BlockSlotTexture")`
- **ctor** `error("Invalid offset for SpecialSlotTexture")`
- **ctor** `error("Offset out of bounds for SpecialSlotTexture")`
- **ctor** `error("Invalid string length for SpecialSlotTexture")`
- **ctor** `error("SpecialSlotTexture exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading SpecialSlotTexture")`
- **ctor** `error("Invalid offset for LocalizationKey")`
- **ctor** `error("Offset out of bounds for LocalizationKey")`
- **ctor** `error("Invalid string length for LocalizationKey")`
- **ctor** `error("LocalizationKey exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading LocalizationKey")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 23)`
- **ctor** `getIntLE(offset + 27)`
- **ctor** `getIntLE(offset + 31)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 23)`
- **ctor** `getIntLE(offset + 27)`
- **ctor** `getIntLE(offset + 31)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 23)`
- **ctor** `getIntLE(offset + 27)`
- **ctor** `getIntLE(offset + 31)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.textColor != null)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.itemTooltipTexture != null)`
- **ctor** `if(this.itemTooltipArrowTexture != null)`
- **ctor** `if(this.slotTexture != null)`
- **ctor** `if(this.blockSlotTexture != null)`
- **ctor** `if(this.specialSlotTexture != null)`
- **ctor** `if(this.localizationKey != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(itemTooltipTextureOffset < 0)`
- **ctor** `if(itemTooltipTextureLen < 0)`
- **ctor** `if(itemTooltipTextureLen > 4096000)`
- **ctor** `if(itemTooltipArrowTextureOffset < 0)`
- **ctor** `if(itemTooltipArrowTextureLen < 0)`
- **ctor** `if(itemTooltipArrowTextureLen > 4096000)`
- **ctor** `if(slotTextureOffset < 0)`
- **ctor** `if(slotTextureLen < 0)`
- **ctor** `if(slotTextureLen > 4096000)`
- **ctor** `if(blockSlotTextureOffset < 0)`
- **ctor** `if(blockSlotTextureLen < 0)`
- **ctor** `if(blockSlotTextureLen > 4096000)`
- **ctor** `if(specialSlotTextureOffset < 0)`
- **ctor** `if(specialSlotTextureLen < 0)`
- **ctor** `if(specialSlotTextureLen > 4096000)`
- **ctor** `if(localizationKeyOffset < 0)`
- **ctor** `if(localizationKeyLen < 0)`
- **ctor** `if(localizationKeyLen > 4096000)`
- **ctor** `if(obj instanceof ItemQuality)`
- **method** `public ItemQuality(@Nullable String id, @Nullable String itemTooltipTexture, @Nullable String itemTooltipArrowTexture, @Nullable String slotTexture, @Nullable String blockSlotTexture, @Nullable String specialSlotTexture, @Nullable Color textColor, @Nullable String localizationKey, boolean visibleQualityLabel, boolean renderSpecialSlot, boolean hideFromSearch)`
- **method** `public ItemQuality()`
- **method** `public ItemQuality(@Nonnull ItemQuality other)`
- **method** `new ItemQuality()`
- **method** `new ItemQuality()`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("ItemTooltipTexture", itemTooltipTextureLen)`
- **ctor** `negativeLength("ItemTooltipArrowTexture", itemTooltipArrowTextureLen)`
- **ctor** `negativeLength("SlotTexture", slotTextureLen)`
- **ctor** `negativeLength("BlockSlotTexture", blockSlotTextureLen)`
- **ctor** `negativeLength("SpecialSlotTexture", specialSlotTextureLen)`
- **ctor** `negativeLength("LocalizationKey", localizationKeyLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, varPos4)`
- **ctor** `peek(buf, varPos5)`
- **ctor** `peek(buf, varPos6)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buf, pos4)`
- **ctor** `peek(buf, pos5)`
- **ctor** `peek(buf, pos6)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos3, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos4, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos5, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos6, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(itemTooltipTextureOffsetSlot, -1)`
- **ctor** `setIntLE(itemTooltipArrowTextureOffsetSlot, -1)`
- **ctor** `setIntLE(slotTextureOffsetSlot, -1)`
- **ctor** `setIntLE(blockSlotTextureOffsetSlot, -1)`
- **ctor** `setIntLE(specialSlotTextureOffsetSlot, -1)`
- **ctor** `setIntLE(localizationKeyOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringSize(this.itemTooltipTexture)`
- **ctor** `stringSize(this.itemTooltipArrowTexture)`
- **ctor** `stringSize(this.slotTexture)`
- **ctor** `stringSize(this.blockSlotTexture)`
- **ctor** `stringSize(this.specialSlotTexture)`
- **ctor** `stringSize(this.localizationKey)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **ctor** `stringTooLong("ItemTooltipTexture", itemTooltipTextureLen, 4096000)`
- **ctor** `stringTooLong("ItemTooltipArrowTexture", itemTooltipArrowTextureLen, 4096000)`
- **ctor** `stringTooLong("SlotTexture", slotTextureLen, 4096000)`
- **ctor** `stringTooLong("BlockSlotTexture", blockSlotTextureLen, 4096000)`
- **ctor** `stringTooLong("SpecialSlotTexture", specialSlotTextureLen, 4096000)`
- **ctor** `stringTooLong("LocalizationKey", localizationKeyLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.visibleQualityLabel ? 1 : 0)`
- **ctor** `writeByte(this.renderSpecialSlot ? 1 : 0)`
- **ctor** `writeByte(this.hideFromSearch ? 1 : 0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeVarString(buf, this.itemTooltipTexture, 4096000)`
- **ctor** `writeVarString(buf, this.itemTooltipArrowTexture, 4096000)`
- **ctor** `writeVarString(buf, this.slotTexture, 4096000)`
- **ctor** `writeVarString(buf, this.blockSlotTexture, 4096000)`
- **ctor** `writeVarString(buf, this.specialSlotTexture, 4096000)`
- **ctor** `writeVarString(buf, this.localizationKey, 4096000)`
- **ctor** `writeZero(3)`

