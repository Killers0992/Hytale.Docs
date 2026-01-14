# protocol/CooldownConditionInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/CooldownConditionInteraction.java`

## Types

### class `CooldownConditionInteraction`

```java
public class CooldownConditionInteraction extends SimpleInteraction
```

#### Fields

- `int arrLen`
- `int cameraOffset`
- `int cameraOffsetSlot`
- `ValidationResult cameraResult`
- `String cooldownId`  
  _public_
- `int cooldownIdLen`
- `int cooldownIdLen`
- `int cooldownIdOffset`
- `int cooldownIdOffsetSlot`
- `CooldownConditionInteraction copy`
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
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `GameMode key`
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
- `CooldownConditionInteraction obj`
- `return obj`
- `CooldownConditionInteraction other`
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

#### Methods / Constructors

- **ctor** `arrayTooLong("Tags", tagsCount, 4096000)`
- **ctor** `arrayTooLong("Tags", this.tags.length, 4096000)`
- **method** `CooldownConditionInteraction clone()`  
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
- **method** `public CooldownConditionInteraction()`
- **method** `public CooldownConditionInteraction(@Nonnull WaitForDataFrom waitForDataFrom, @Nullable InteractionEffects effects, float horizontalSpeedMultiplier, float runTime, boolean cancelOnItemChange, @Nullable Map<GameMode, InteractionSettings> settings, @Nullable InteractionRules rules, @Nullable int[] tags, @Nullable InteractionCameraSettings camera, int next, int failed, @Nullable String cooldownId)`
- **method** `public CooldownConditionInteraction(@Nonnull CooldownConditionInteraction other)`
- **method** `new CooldownConditionInteraction()`
- **method** `new CooldownConditionInteraction()`
- **method** `CooldownConditionInteraction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `deserialize(buf, varPos2)`
- **ctor** `deserialize(buf, varPos4)`
- **ctor** `dictionaryTooLarge("Settings", settingsCount, 4096000)`
- **ctor** `duplicateKey("settings", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 43 bytes")`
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
- **ctor** `error("Invalid offset for CooldownId")`
- **ctor** `error("Offset out of bounds for CooldownId")`
- **ctor** `error("Invalid string length for CooldownId")`
- **ctor** `error("CooldownId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading CooldownId")`
- **ctor** `for(int i = 0; i < settingsCount; i++)`
- **ctor** `for(int i = 0; i < tagsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < settingsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 2)`
- **ctor** `getFloatLE(offset + 6)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 23)`
- **ctor** `getIntLE(offset + 27)`
- **ctor** `getIntLE(offset + 31)`
- **ctor** `getIntLE(varPos3 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 35)`
- **ctor** `getIntLE(offset + 39)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 23)`
- **ctor** `getIntLE(offset + 27)`
- **ctor** `getIntLE(offset + 31)`
- **ctor** `getIntLE(offset + 35)`
- **ctor** `getIntLE(offset + 39)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 23)`
- **ctor** `getIntLE(offset + 27)`
- **ctor** `getIntLE(offset + 31)`
- **ctor** `getIntLE(offset + 35)`
- **ctor** `getIntLE(offset + 39)`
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
- **ctor** `hashCode(this.cooldownId)`
- **ctor** `if(this.effects != null)`
- **ctor** `if(this.rules != null)`
- **ctor** `if(this.tags != null)`
- **ctor** `if(this.camera != null)`
- **ctor** `if(this.cooldownId != null)`
- **ctor** `if(effectsOffset < 0)`
- **ctor** `if(settingsOffset < 0)`
- **ctor** `if(settingsCount < 0)`
- **ctor** `if(settingsCount > 4096000)`
- **ctor** `if(rulesOffset < 0)`
- **ctor** `if(tagsOffset < 0)`
- **ctor** `if(tagsCount < 0)`
- **ctor** `if(tagsCount > 4096000)`
- **ctor** `if(cameraOffset < 0)`
- **ctor** `if(cooldownIdOffset < 0)`
- **ctor** `if(cooldownIdLen < 0)`
- **ctor** `if(cooldownIdLen > 4096000)`
- **ctor** `if(this.settings != null)`
- **ctor** `if(obj instanceof CooldownConditionInteraction)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Settings", settingsCount)`
- **ctor** `negativeLength("Tags", tagsCount)`
- **ctor** `negativeLength("CooldownId", cooldownIdLen)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, varPos5)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buf, pos5)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos5, PacketIO.UTF8)`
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
- **ctor** `setIntLE(cooldownIdOffsetSlot, -1)`
- **ctor** `stringSize(this.cooldownId)`
- **ctor** `stringTooLong("CooldownId", cooldownIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.tags.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.cancelOnItemChange ? 1 : 0)`
- **ctor** `writeFloatLE(this.horizontalSpeedMultiplier)`
- **ctor** `writeFloatLE(this.runTime)`
- **ctor** `writeIntLE(this.next)`
- **ctor** `writeIntLE(this.failed)`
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
- **ctor** `writeVarString(buf, this.cooldownId, 4096000)`

