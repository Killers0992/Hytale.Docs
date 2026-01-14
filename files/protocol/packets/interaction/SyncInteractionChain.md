# protocol/packets/interaction/SyncInteractionChain.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interaction/SyncInteractionChain.java`

## Types

### class `SyncInteractionChain`

```java
public class SyncInteractionChain
```

#### Fields

- `int activeHotbarSlot`  
  _public_
- `int activeToolsSlot`  
  _public_
- `int activeUtilitySlot`  
  _public_
- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `byte[] bitfield`
- `int bitfieldSize`
- `int chainId`  
  _public_
- `SyncInteractionChain copy`
- `return copy`
- `InteractionChainData data`  
  _public_
- `int dataOffset`
- `int dataOffsetSlot`
- `ValidationResult dataResult`
- `boolean desync`  
  _public_
- `int elemPos`
- `int elemPos`
- `int equipSlot`  
  _public_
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
- `ForkedChainId forkedId`  
  _public_
- `int forkedIdOffset`
- `int forkedIdOffsetSlot`
- `ValidationResult forkedIdResult`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `boolean initial`  
  _public_
- `InteractionSyncData[] interactionData`  
  _public_
- `byte[] interactionDataBitfield`
- `byte[] interactionDataBitfield`
- `int interactionDataBitfieldSize`
- `int interactionDataBitfieldSize`
- `int interactionDataCount`
- `< interactionDataCount`
- `int interactionDataCount`
- `< interactionDataCount`
- `int interactionDataOffset`
- `int interactionDataOffsetSlot`
- `int interactionDataSize`
- `InteractionType interactionType`  
  _public_
- `String itemInHandId`  
  _public_
- `int itemInHandIdLen`
- `int itemInHandIdLen`
- `int itemInHandIdOffset`
- `int itemInHandIdOffsetSlot`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `SyncInteractionChain[] newForks`  
  _public_
- `int newForksCount`
- `< newForksCount`
- `int newForksCount`
- `< newForksCount`
- `int newForksOffset`
- `int newForksOffsetSlot`
- `int newForksSize`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `SyncInteractionChain obj`
- `return obj`
- `int operationBaseIndex`  
  _public_
- `SyncInteractionChain other`
- `int overrideRootInteraction`  
  _public_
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
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int startPos`
- `InteractionState state`  
  _public_
- `ValidationResult structResult`
- `ValidationResult structResult`
- `String toolsItemId`  
  _public_
- `int toolsItemIdLen`
- `int toolsItemIdLen`
- `int toolsItemIdOffset`
- `int toolsItemIdOffsetSlot`
- `return true`
- `String utilityItemId`  
  _public_
- `int utilityItemIdLen`
- `int utilityItemIdLen`
- `int utilityItemIdOffset`
- `int utilityItemIdOffsetSlot`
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
- `int varPos6`

#### Methods / Constructors

- **ctor** `arrayTooLong("NewForks", newForksCount, 4096000)`
- **ctor** `arrayTooLong("InteractionData", interactionDataCount, 4096000)`
- **ctor** `arrayTooLong("NewForks", this.newForks.length, 4096000)`
- **ctor** `arrayTooLong("InteractionData", this.interactionData.length, 4096000)`
- **method** `SyncInteractionChain clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos3)`
- **ctor** `computeBytesConsumed(buf, pos4)`
- **ctor** `computeBytesConsumed(buf, pos5)`
- **ctor** `computeBytesConsumed(buf, pos6)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `SyncInteractionChain deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos3)`
- **ctor** `deserialize(buf, varPos4)`
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 61 bytes")`
- **ctor** `error("Invalid offset for ItemInHandId")`
- **ctor** `error("Offset out of bounds for ItemInHandId")`
- **ctor** `error("Invalid string length for ItemInHandId")`
- **ctor** `error("ItemInHandId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ItemInHandId")`
- **ctor** `error("Invalid offset for UtilityItemId")`
- **ctor** `error("Offset out of bounds for UtilityItemId")`
- **ctor** `error("Invalid string length for UtilityItemId")`
- **ctor** `error("UtilityItemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading UtilityItemId")`
- **ctor** `error("Invalid offset for ToolsItemId")`
- **ctor** `error("Offset out of bounds for ToolsItemId")`
- **ctor** `error("Invalid string length for ToolsItemId")`
- **ctor** `error("ToolsItemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ToolsItemId")`
- **ctor** `error("Invalid offset for ForkedId")`
- **ctor** `error("Offset out of bounds for ForkedId")`
- **ctor** `error("Invalid offset for Data")`
- **ctor** `error("Offset out of bounds for Data")`
- **ctor** `error("Invalid offset for NewForks")`
- **ctor** `error("Offset out of bounds for NewForks")`
- **ctor** `error("Invalid array count for NewForks")`
- **ctor** `error("NewForks exceeds max length 4096000")`
- **ctor** `error("Invalid offset for InteractionData")`
- **ctor** `error("Offset out of bounds for InteractionData")`
- **ctor** `error("Invalid array count for InteractionData")`
- **ctor** `error("InteractionData exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < newForksCount; i++)`
- **ctor** `for(int i = 0; i < interactionDataCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(i = 0; i < this.interactionData.length; i++)`
- **ctor** `for(i = 0; i < this.interactionData.length; i++)`
- **ctor** `for(InteractionSyncData elem : this.interactionData)`
- **ctor** `for(int i = 0; i < newForksCount; i++)`
- **ctor** `for(int i = 0; i < interactionDataCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 20)`
- **ctor** `getIntLE(offset + 24)`
- **ctor** `getIntLE(offset + 29)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(offset + 49)`
- **ctor** `getIntLE(offset + 53)`
- **ctor** `getIntLE(offset + 57)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(offset + 49)`
- **ctor** `getIntLE(offset + 53)`
- **ctor** `getIntLE(offset + 57)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(offset + 49)`
- **ctor** `getIntLE(offset + 53)`
- **ctor** `getIntLE(offset + 57)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.activeHotbarSlot)`
- **ctor** `hashCode(this.activeUtilitySlot)`
- **ctor** `hashCode(this.activeToolsSlot)`
- **ctor** `hashCode(this.itemInHandId)`
- **ctor** `hashCode(this.utilityItemId)`
- **ctor** `hashCode(this.toolsItemId)`
- **ctor** `hashCode(this.initial)`
- **ctor** `hashCode(this.desync)`
- **ctor** `hashCode(this.overrideRootInteraction)`
- **ctor** `hashCode(this.interactionType)`
- **ctor** `hashCode(this.equipSlot)`
- **ctor** `hashCode(this.chainId)`
- **ctor** `hashCode(this.forkedId)`
- **ctor** `hashCode(this.data)`
- **ctor** `hashCode(this.state)`
- **ctor** `hashCode(this.operationBaseIndex)`
- **ctor** `if(this.itemInHandId != null)`
- **ctor** `if(this.utilityItemId != null)`
- **ctor** `if(this.toolsItemId != null)`
- **ctor** `if(this.forkedId != null)`
- **ctor** `if(this.data != null)`
- **ctor** `if(this.newForks != null)`
- **ctor** `if(this.interactionData != null)`
- **ctor** `if(this.newForks != null)`
- **ctor** `if(this.interactionData != null)`
- **ctor** `if(itemInHandIdOffset < 0)`
- **ctor** `if(itemInHandIdLen < 0)`
- **ctor** `if(itemInHandIdLen > 4096000)`
- **ctor** `if(utilityItemIdOffset < 0)`
- **ctor** `if(utilityItemIdLen < 0)`
- **ctor** `if(utilityItemIdLen > 4096000)`
- **ctor** `if(toolsItemIdOffset < 0)`
- **ctor** `if(toolsItemIdLen < 0)`
- **ctor** `if(toolsItemIdLen > 4096000)`
- **ctor** `if(forkedIdOffset < 0)`
- **ctor** `if(dataOffset < 0)`
- **ctor** `if(newForksOffset < 0)`
- **ctor** `if(newForksCount < 0)`
- **ctor** `if(newForksCount > 4096000)`
- **ctor** `if(interactionDataOffset < 0)`
- **ctor** `if(interactionDataCount < 0)`
- **ctor** `if(interactionDataCount > 4096000)`
- **ctor** `if(obj instanceof SyncInteractionChain)`
- **ctor** `length(buf, varPos5)`
- **ctor** `length(buf, varPos6)`
- **ctor** `length(buf, pos5)`
- **ctor** `length(buf, pos6)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ItemInHandId", itemInHandIdLen)`
- **ctor** `negativeLength("UtilityItemId", utilityItemIdLen)`
- **ctor** `negativeLength("ToolsItemId", toolsItemIdLen)`
- **ctor** `negativeLength("NewForks", newForksCount)`
- **ctor** `negativeLength("InteractionData", interactionDataCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos5)`
- **ctor** `peek(buf, varPos6)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos5)`
- **ctor** `peek(buf, pos6)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readBytes(buf, varPos6 + varIntLen, interactionDataBitfieldSize)`
- **ctor** `readBytes(buf, pos6, bitfieldSize)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(itemInHandIdOffsetSlot, -1)`
- **ctor** `setIntLE(utilityItemIdOffsetSlot, -1)`
- **ctor** `setIntLE(toolsItemIdOffsetSlot, -1)`
- **ctor** `setIntLE(forkedIdOffsetSlot, -1)`
- **ctor** `setIntLE(dataOffsetSlot, -1)`
- **ctor** `setIntLE(newForksOffsetSlot, -1)`
- **ctor** `setIntLE(interactionDataOffsetSlot, -1)`
- **ctor** `stringSize(this.itemInHandId)`
- **ctor** `stringSize(this.utilityItemId)`
- **ctor** `stringSize(this.toolsItemId)`
- **ctor** `stringTooLong("ItemInHandId", itemInHandIdLen, 4096000)`
- **ctor** `stringTooLong("UtilityItemId", utilityItemIdLen, 4096000)`
- **ctor** `stringTooLong("ToolsItemId", toolsItemIdLen, 4096000)`
- **method** `public SyncInteractionChain(int activeHotbarSlot, int activeUtilitySlot, int activeToolsSlot, @Nullable String itemInHandId, @Nullable String utilityItemId, @Nullable String toolsItemId, boolean initial, boolean desync, int overrideRootInteraction, @Nonnull InteractionType interactionType, int equipSlot, int chainId, @Nullable ForkedChainId forkedId, @Nullable InteractionChainData data, @Nonnull InteractionState state, @Nullable SyncInteractionChain[] newForks, int operationBaseIndex, @Nullable InteractionSyncData[] interactionData)`
- **method** `public SyncInteractionChain(@Nonnull SyncInteractionChain other)`
- **method** `new SyncInteractionChain()`
- **method** `new SyncInteractionChain()`
- **method** `public SyncInteractionChain()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.newForks.length)`
- **ctor** `write(buf, this.interactionData.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.initial ? 1 : 0)`
- **ctor** `writeByte(this.desync ? 1 : 0)`
- **ctor** `writeBytes(interactionDataBitfield)`
- **ctor** `writeIntLE(this.activeHotbarSlot)`
- **ctor** `writeIntLE(this.activeUtilitySlot)`
- **ctor** `writeIntLE(this.activeToolsSlot)`
- **ctor** `writeIntLE(this.overrideRootInteraction)`
- **ctor** `writeIntLE(this.equipSlot)`
- **ctor** `writeIntLE(this.chainId)`
- **ctor** `writeIntLE(this.operationBaseIndex)`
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
- **ctor** `writeVarString(buf, this.itemInHandId, 4096000)`
- **ctor** `writeVarString(buf, this.utilityItemId, 4096000)`
- **ctor** `writeVarString(buf, this.toolsItemId, 4096000)`

