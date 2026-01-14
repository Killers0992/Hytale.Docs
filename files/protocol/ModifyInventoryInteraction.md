# protocol/ModifyInventoryInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ModifyInventoryInteraction.java`

## Types

### class `ModifyInventoryInteraction`

```java
public class ModifyInventoryInteraction extends SimpleInteraction /* */
```

#### Fields

- `double adjustHeldItemDurability`  
  _public_
- `int adjustHeldItemQuantity`  
  _public_
- `int arrLen`
- `String brokenItem`  
  _public_
- `int brokenItemLen`
- `int brokenItemLen`
- `int brokenItemOffset`
- `int brokenItemOffsetSlot`
- `int cameraOffset`
- `int cameraOffsetSlot`
- `ValidationResult cameraResult`
- `ModifyInventoryInteraction copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `int effectsOffset`
- `int effectsOffsetSlot`
- `ValidationResult effectsResult`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `int fieldOffset5`
- `int fieldOffset6`
- `int fieldOffset7`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `ItemWithAllMetadata itemToAdd`  
  _public_
- `int itemToAddOffset`
- `int itemToAddOffsetSlot`
- `ValidationResult itemToAddResult`
- `ItemWithAllMetadata itemToRemove`  
  _public_
- `int itemToRemoveOffset`
- `int itemToRemoveOffsetSlot`
- `ValidationResult itemToRemoveResult`
- `GameMode key`
- `InteractionSettings> m`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `ModifyInventoryInteraction obj`
- `return obj`
- `ModifyInventoryInteraction other`
- `int pos`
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
- `int pos7`
- `GameMode requiredGameMode`  
  _public_
- `int result`
- `return result`
- `int rulesOffset`
- `int rulesOffsetSlot`
- `ValidationResult rulesResult`
- `int settingsCount`
- `< settingsCount`
- `int settingsCount`
- `< settingsCount`
- `int settingsOffset`
- `int settingsOffsetSlot`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `int tagsCount`
- `< tagsCount`
- `int tagsCount`
- `int tagsOffset`
- `int tagsOffsetSlot`
- `return true`
- `InteractionSettings val`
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
- `int varPos7`

#### Methods / Constructors

- **ctor** `arrayTooLong("Tags", tagsCount, 4096000)`
- **ctor** `arrayTooLong("Tags", this.tags.length, 4096000)`
- **method** `ModifyInventoryInteraction clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buf, pos4)`
- **ctor** `computeBytesConsumed(buf, pos5)`
- **ctor** `computeBytesConsumed(buf, pos6)`
- **ctor** `computeBytesConsumed(buffer, pos)`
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
- **ctor** `computeSize()`
- **method** `ModifyInventoryInteraction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `deserialize(buf, varPos2)`
- **ctor** `deserialize(buf, varPos4)`
- **ctor** `deserialize(buf, varPos5)`
- **ctor** `deserialize(buf, varPos6)`
- **ctor** `dictionaryTooLarge("Settings", settingsCount, 4096000)`
- **ctor** `duplicateKey("settings", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 65 bytes")`
- **ctor** `error("Invalid offset for Effects")`
- **ctor** `error("Offset out of bounds for Effects")`
- **ctor** `error("Invalid offset for Settings")`
- **ctor** `error("Offset out of bounds for Settings")`
- **ctor** `error("Invalid dictionary count for Settings")`
- **ctor** `error("Settings exceeds max length 4096000")`
- **ctor** `error("Invalid offset for Rules")`
- **ctor** `error("Offset out of bounds for Rules")`
- **ctor** `error("Invalid offset for Tags")`
- **ctor** `error("Offset out of bounds for Tags")`
- **ctor** `error("Invalid array count for Tags")`
- **ctor** `error("Tags exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Tags")`
- **ctor** `error("Invalid offset for Camera")`
- **ctor** `error("Offset out of bounds for Camera")`
- **ctor** `error("Invalid offset for ItemToRemove")`
- **ctor** `error("Offset out of bounds for ItemToRemove")`
- **ctor** `error("Invalid offset for ItemToAdd")`
- **ctor** `error("Offset out of bounds for ItemToAdd")`
- **ctor** `error("Invalid offset for BrokenItem")`
- **ctor** `error("Offset out of bounds for BrokenItem")`
- **ctor** `error("Invalid string length for BrokenItem")`
- **ctor** `error("BrokenItem exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading BrokenItem")`
- **ctor** `for(int i = 0; i < settingsCount; i++)`
- **ctor** `for(int i = 0; i < tagsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < settingsCount; i++)`
- **ctor** `getDoubleLE(offset + 25)`
- **ctor** `getFloatLE(offset + 3)`
- **ctor** `getFloatLE(offset + 7)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 16)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(varPos3 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 49)`
- **ctor** `getIntLE(offset + 53)`
- **ctor** `getIntLE(offset + 57)`
- **ctor** `getIntLE(offset + 61)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(offset + 49)`
- **ctor** `getIntLE(offset + 53)`
- **ctor** `getIntLE(offset + 57)`
- **ctor** `getIntLE(offset + 61)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(offset + 49)`
- **ctor** `getIntLE(offset + 53)`
- **ctor** `getIntLE(offset + 57)`
- **ctor** `getIntLE(offset + 61)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.waitForDataFrom)`
- **ctor** `hashCode(this.effects)`
- **ctor** `hashCode(this.horizontalSpeedMultiplier)`
- **ctor** `hashCode(this.runTime)`
- **ctor** `hashCode(this.cancelOnItemChange)`
- **ctor** `hashCode(this.settings)`
- **ctor** `hashCode(this.rules)`
- **ctor** `hashCode(this.tags)`
- **ctor** `hashCode(this.camera)`
- **ctor** `hashCode(this.next)`
- **ctor** `hashCode(this.failed)`
- **ctor** `hashCode(this.requiredGameMode)`
- **ctor** `hashCode(this.itemToRemove)`
- **ctor** `hashCode(this.adjustHeldItemQuantity)`
- **ctor** `hashCode(this.itemToAdd)`
- **ctor** `hashCode(this.brokenItem)`
- **ctor** `hashCode(this.adjustHeldItemDurability)`
- **ctor** `if(this.requiredGameMode != null)`
- **ctor** `if(this.effects != null)`
- **ctor** `if(this.rules != null)`
- **ctor** `if(this.tags != null)`
- **ctor** `if(this.camera != null)`
- **ctor** `if(this.itemToRemove != null)`
- **ctor** `if(this.itemToAdd != null)`
- **ctor** `if(this.brokenItem != null)`
- **ctor** `if(effectsOffset < 0)`
- **ctor** `if(settingsOffset < 0)`
- **ctor** `if(settingsCount < 0)`
- **ctor** `if(settingsCount > 4096000)`
- **ctor** `if(rulesOffset < 0)`
- **ctor** `if(tagsOffset < 0)`
- **ctor** `if(tagsCount < 0)`
- **ctor** `if(tagsCount > 4096000)`
- **ctor** `if(cameraOffset < 0)`
- **ctor** `if(itemToRemoveOffset < 0)`
- **ctor** `if(itemToAddOffset < 0)`
- **ctor** `if(brokenItemOffset < 0)`
- **ctor** `if(brokenItemLen < 0)`
- **ctor** `if(brokenItemLen > 4096000)`
- **ctor** `if(this.settings != null)`
- **ctor** `if(obj instanceof ModifyInventoryInteraction)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **method** `public ModifyInventoryInteraction(@Nonnull WaitForDataFrom waitForDataFrom, @Nullable InteractionEffects effects, float horizontalSpeedMultiplier, float runTime, boolean cancelOnItemChange, @Nullable Map<GameMode, InteractionSettings> settings, @Nullable InteractionRules rules, @Nullable int[] tags, @Nullable InteractionCameraSettings camera, int next, int failed, @Nullable GameMode requiredGameMode, @Nullable ItemWithAllMetadata itemToRemove, int adjustHeldItemQuantity, @Nullable ItemWithAllMetadata itemToAdd, @Nullable String brokenItem, double adjustHeldItemDurability)`
- **method** `public ModifyInventoryInteraction()`
- **method** `public ModifyInventoryInteraction(@Nonnull ModifyInventoryInteraction other)`
- **method** `new ModifyInventoryInteraction()`
- **method** `new ModifyInventoryInteraction()`
- **ctor** `negativeLength("Settings", settingsCount)`
- **ctor** `negativeLength("Tags", tagsCount)`
- **ctor** `negativeLength("BrokenItem", brokenItemLen)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, varPos7)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buf, pos7)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readBytes(buf, offset, 2)`
- **ctor** `readBytes(buf, offset, 2)`
- **ctor** `readBytes(buffer, offset, 2)`
- **ctor** `readVarString(buf, varPos7, PacketIO.UTF8)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(effectsOffsetSlot, -1)`
- **ctor** `setIntLE(settingsOffsetSlot, -1)`
- **ctor** `setIntLE(rulesOffsetSlot, -1)`
- **ctor** `setIntLE(tagsOffsetSlot, -1)`
- **ctor** `setIntLE(cameraOffsetSlot, -1)`
- **ctor** `setIntLE(itemToRemoveOffsetSlot, -1)`
- **ctor** `setIntLE(itemToAddOffsetSlot, -1)`
- **ctor** `setIntLE(brokenItemOffsetSlot, -1)`
- **ctor** `stringSize(this.brokenItem)`
- **ctor** `stringTooLong("BrokenItem", brokenItemLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.tags.length)`
- **ctor** `writeByte(this.cancelOnItemChange ? 1 : 0)`
- **ctor** `writeBytes(nullBits)`
- **ctor** `writeDoubleLE(this.adjustHeldItemDurability)`
- **ctor** `writeFloatLE(this.horizontalSpeedMultiplier)`
- **ctor** `writeFloatLE(this.runTime)`
- **ctor** `writeIntLE(this.next)`
- **ctor** `writeIntLE(this.failed)`
- **ctor** `writeIntLE(this.adjustHeldItemQuantity)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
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
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.brokenItem, 4096000)`
- **ctor** `writeZero(1)`

