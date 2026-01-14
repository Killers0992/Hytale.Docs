# protocol/ChangeBlockInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ChangeBlockInteraction.java`

## Types

### class `ChangeBlockInteraction`

```java
public class ChangeBlockInteraction extends SimpleBlockInteraction
```

#### Fields

- `int arrLen`
- `Integer> blockChanges`
- `int blockChangesCount`
- `< blockChangesCount`
- `int blockChangesCount`
- `< blockChangesCount`
- `int blockChangesOffset`
- `int blockChangesOffsetSlot`
- `int cameraOffset`
- `int cameraOffsetSlot`
- `ValidationResult cameraResult`
- `ChangeBlockInteraction copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictLen`
- `< dictLen`
- `int dictPos`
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
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `GameMode key`
- `int key`
- `InteractionSettings> m`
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
- `ChangeBlockInteraction obj`
- `return obj`
- `ChangeBlockInteraction other`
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
- `boolean requireNotBroken`  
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
- `int startPos`
- `int tagsCount`
- `< tagsCount`
- `int tagsCount`
- `int tagsOffset`
- `int tagsOffsetSlot`
- `return true`
- `InteractionSettings val`
- `int val`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`
- `int varPos4`
- `int varPos5`
- `int worldSoundEventIndex`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("Tags", tagsCount, 4096000)`
- **ctor** `arrayTooLong("Tags", this.tags.length, 4096000)`
- **method** `public ChangeBlockInteraction()`
- **method** `public ChangeBlockInteraction(@Nonnull WaitForDataFrom waitForDataFrom, @Nullable InteractionEffects effects, float horizontalSpeedMultiplier, float runTime, boolean cancelOnItemChange, @Nullable Map<GameMode, InteractionSettings> settings, @Nullable InteractionRules rules, @Nullable int[] tags, @Nullable InteractionCameraSettings camera, int next, int failed, boolean useLatestTarget, @Nullable Map<Integer, Integer> blockChanges, int worldSoundEventIndex, boolean requireNotBroken)`
- **method** `public ChangeBlockInteraction(@Nonnull ChangeBlockInteraction other)`
- **method** `new ChangeBlockInteraction()`
- **method** `new ChangeBlockInteraction()`
- **method** `ChangeBlockInteraction clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buf, pos4)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `ChangeBlockInteraction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `deserialize(buf, varPos2)`
- **ctor** `deserialize(buf, varPos4)`
- **ctor** `dictionaryTooLarge("Settings", settingsCount, 4096000)`
- **ctor** `dictionaryTooLarge("BlockChanges", blockChangesCount, 4096000)`
- **ctor** `duplicateKey("settings", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 49 bytes")`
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
- **ctor** `error("Invalid offset for BlockChanges")`
- **ctor** `error("Offset out of bounds for BlockChanges")`
- **ctor** `error("Invalid dictionary count for BlockChanges")`
- **ctor** `error("BlockChanges exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `for(int i = 0; i < settingsCount; i++)`
- **ctor** `for(int i = 0; i < tagsCount; i++)`
- **ctor** `for(int i = 0; i < blockChangesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < settingsCount; i++)`
- **ctor** `for(int i = 0; i < blockChangesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 2)`
- **ctor** `getFloatLE(offset + 6)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 20)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 29)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(varPos3 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(dictPos)`
- **ctor** `getIntLE(dictPos)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 29)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 29)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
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
- **ctor** `hashCode(this.useLatestTarget)`
- **ctor** `hashCode(this.blockChanges)`
- **ctor** `hashCode(this.worldSoundEventIndex)`
- **ctor** `hashCode(this.requireNotBroken)`
- **ctor** `if(this.effects != null)`
- **ctor** `if(this.rules != null)`
- **ctor** `if(this.tags != null)`
- **ctor** `if(this.camera != null)`
- **ctor** `if(effectsOffset < 0)`
- **ctor** `if(settingsOffset < 0)`
- **ctor** `if(settingsCount < 0)`
- **ctor** `if(settingsCount > 4096000)`
- **ctor** `if(rulesOffset < 0)`
- **ctor** `if(tagsOffset < 0)`
- **ctor** `if(tagsCount < 0)`
- **ctor** `if(tagsCount > 4096000)`
- **ctor** `if(cameraOffset < 0)`
- **ctor** `if(blockChangesOffset < 0)`
- **ctor** `if(blockChangesCount < 0)`
- **ctor** `if(blockChangesCount > 4096000)`
- **ctor** `if(this.settings != null)`
- **ctor** `if(obj instanceof ChangeBlockInteraction)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buf, varPos5)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buf, pos5)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Settings", settingsCount)`
- **ctor** `negativeLength("Tags", tagsCount)`
- **ctor** `negativeLength("BlockChanges", blockChangesCount)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, varPos5)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buf, pos5)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(effectsOffsetSlot, -1)`
- **ctor** `setIntLE(settingsOffsetSlot, -1)`
- **ctor** `setIntLE(rulesOffsetSlot, -1)`
- **ctor** `setIntLE(tagsOffsetSlot, -1)`
- **ctor** `setIntLE(cameraOffsetSlot, -1)`
- **ctor** `setIntLE(blockChangesOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.tags.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.cancelOnItemChange ? 1 : 0)`
- **ctor** `writeByte(this.useLatestTarget ? 1 : 0)`
- **ctor** `writeByte(this.requireNotBroken ? 1 : 0)`
- **ctor** `writeFloatLE(this.horizontalSpeedMultiplier)`
- **ctor** `writeFloatLE(this.runTime)`
- **ctor** `writeIntLE(this.next)`
- **ctor** `writeIntLE(this.failed)`
- **ctor** `writeIntLE(this.worldSoundEventIndex)`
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

