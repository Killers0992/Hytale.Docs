# protocol/MovementConditionInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/MovementConditionInteraction.java`

## Types

### class `MovementConditionInteraction`

```java
public class MovementConditionInteraction extends SimpleInteraction
```

#### Fields

- `int arrLen`
- `int back`  
  _public_
- `int backLeft`  
  _public_
- `int backRight`  
  _public_
- `int cameraOffset`
- `int cameraOffsetSlot`
- `ValidationResult cameraResult`
- `MovementConditionInteraction copy`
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
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int forward`  
  _public_
- `int forwardLeft`  
  _public_
- `int forwardRight`  
  _public_
- `int i`
- `int i`
- `int i`
- `int i`
- `GameMode key`
- `int left`  
  _public_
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
- `MovementConditionInteraction obj`
- `return obj`
- `MovementConditionInteraction other`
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
- `int result`
- `return result`
- `int right`  
  _public_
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

#### Methods / Constructors

- **ctor** `arrayTooLong("Tags", tagsCount, 4096000)`
- **ctor** `arrayTooLong("Tags", this.tags.length, 4096000)`
- **method** `MovementConditionInteraction clone()`  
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
- **method** `MovementConditionInteraction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `deserialize(buf, varPos2)`
- **ctor** `deserialize(buf, varPos4)`
- **ctor** `dictionaryTooLarge("Settings", settingsCount, 4096000)`
- **ctor** `duplicateKey("settings", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 71 bytes")`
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
- **ctor** `getIntLE(offset + 35)`
- **ctor** `getIntLE(offset + 39)`
- **ctor** `getIntLE(offset + 43)`
- **ctor** `getIntLE(offset + 47)`
- **ctor** `getIntLE(offset + 51)`
- **ctor** `getIntLE(offset + 55)`
- **ctor** `getIntLE(offset + 59)`
- **ctor** `getIntLE(offset + 63)`
- **ctor** `getIntLE(varPos3 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 67)`
- **ctor** `getIntLE(offset + 51)`
- **ctor** `getIntLE(offset + 55)`
- **ctor** `getIntLE(offset + 59)`
- **ctor** `getIntLE(offset + 63)`
- **ctor** `getIntLE(offset + 67)`
- **ctor** `getIntLE(offset + 51)`
- **ctor** `getIntLE(offset + 55)`
- **ctor** `getIntLE(offset + 59)`
- **ctor** `getIntLE(offset + 63)`
- **ctor** `getIntLE(offset + 67)`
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
- **ctor** `hashCode(this.forward)`
- **ctor** `hashCode(this.back)`
- **ctor** `hashCode(this.left)`
- **ctor** `hashCode(this.right)`
- **ctor** `hashCode(this.forwardLeft)`
- **ctor** `hashCode(this.forwardRight)`
- **ctor** `hashCode(this.backLeft)`
- **ctor** `hashCode(this.backRight)`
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
- **ctor** `if(this.settings != null)`
- **ctor** `if(obj instanceof MovementConditionInteraction)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **method** `public MovementConditionInteraction()`
- **method** `public MovementConditionInteraction(@Nonnull WaitForDataFrom waitForDataFrom, @Nullable InteractionEffects effects, float horizontalSpeedMultiplier, float runTime, boolean cancelOnItemChange, @Nullable Map<GameMode, InteractionSettings> settings, @Nullable InteractionRules rules, @Nullable int[] tags, @Nullable InteractionCameraSettings camera, int next, int failed, int forward, int back, int left, int right, int forwardLeft, int forwardRight, int backLeft, int backRight)`
- **method** `public MovementConditionInteraction(@Nonnull MovementConditionInteraction other)`
- **method** `new MovementConditionInteraction()`
- **method** `new MovementConditionInteraction()`
- **ctor** `negativeLength("Settings", settingsCount)`
- **ctor** `negativeLength("Tags", tagsCount)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos3)`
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
- **ctor** `writeIntLE(this.forward)`
- **ctor** `writeIntLE(this.back)`
- **ctor** `writeIntLE(this.left)`
- **ctor** `writeIntLE(this.right)`
- **ctor** `writeIntLE(this.forwardLeft)`
- **ctor** `writeIntLE(this.forwardRight)`
- **ctor** `writeIntLE(this.backLeft)`
- **ctor** `writeIntLE(this.backRight)`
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

