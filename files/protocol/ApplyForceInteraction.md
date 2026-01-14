# protocol/ApplyForceInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ApplyForceInteraction.java`

## Types

### class `ApplyForceInteraction`

```java
public class ApplyForceInteraction extends SimpleInteraction
```

#### Fields

- `int arrLen`
- `int arrLen`
- `< arrLen`
- `int cameraOffset`
- `int cameraOffsetSlot`
- `ValidationResult cameraResult`
- `ChangeVelocityType changeVelocityType`  
  _public_
- `float collisionCheckDelay`  
  _public_
- `int collisionNext`  
  _public_
- `ApplyForceInteraction copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `float duration`  
  _public_
- `int effectsOffset`
- `int effectsOffsetSlot`
- `ValidationResult effectsResult`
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
- `AppliedForce[] forces`  
  _public_
- `int forcesCount`
- `< forcesCount`
- `int forcesCount`
- `int forcesOffset`
- `int forcesOffsetSlot`
- `float groundCheckDelay`  
  _public_
- `int groundNext`  
  _public_
- `int i`
- `int i`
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
- `ApplyForceInteraction obj`
- `return obj`
- `ApplyForceInteraction other`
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
- `float raycastDistance`  
  _public_
- `float raycastHeightOffset`  
  _public_
- `RaycastMode raycastMode`  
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
- `VelocityConfig velocityConfig`  
  _public_
- `FloatRange verticalClamp`  
  _public_
- `boolean waitForCollision`  
  _public_
- `boolean waitForGround`  
  _public_

#### Methods / Constructors

- **method** `public ApplyForceInteraction(@Nonnull WaitForDataFrom waitForDataFrom, @Nullable InteractionEffects effects, float horizontalSpeedMultiplier, float runTime, boolean cancelOnItemChange, @Nullable Map<GameMode, InteractionSettings> settings, @Nullable InteractionRules rules, @Nullable int[] tags, @Nullable InteractionCameraSettings camera, int next, int failed, @Nullable VelocityConfig velocityConfig, @Nonnull ChangeVelocityType changeVelocityType, @Nullable AppliedForce[] forces, float duration, @Nullable FloatRange verticalClamp, boolean waitForGround, boolean waitForCollision, float groundCheckDelay, float collisionCheckDelay, int groundNext, int collisionNext, float raycastDistance, float raycastHeightOffset, @Nonnull RaycastMode raycastMode)`
- **method** `public ApplyForceInteraction(@Nonnull ApplyForceInteraction other)`
- **method** `new ApplyForceInteraction()`
- **method** `new ApplyForceInteraction()`
- **method** `public ApplyForceInteraction()`
- **ctor** `arrayTooLong("Tags", tagsCount, 4096000)`
- **ctor** `arrayTooLong("Forces", forcesCount, 4096000)`
- **ctor** `arrayTooLong("Tags", this.tags.length, 4096000)`
- **ctor** `arrayTooLong("Forces", this.forces.length, 4096000)`
- **method** `ApplyForceInteraction clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buf, pos4)`
- **ctor** `computeBytesConsumed(buf, pos5)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `ApplyForceInteraction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 19)`
- **ctor** `deserialize(buf, offset + 45)`
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `deserialize(buf, varPos2)`
- **ctor** `deserialize(buf, varPos4)`
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `dictionaryTooLarge("Settings", settingsCount, 4096000)`
- **ctor** `duplicateKey("settings", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 104 bytes")`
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
- **ctor** `error("Invalid offset for Forces")`
- **ctor** `error("Offset out of bounds for Forces")`
- **ctor** `error("Invalid array count for Forces")`
- **ctor** `error("Forces exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Forces")`
- **ctor** `for(int i = 0; i < settingsCount; i++)`
- **ctor** `for(int i = 0; i < tagsCount; i++)`
- **ctor** `for(int i = 0; i < forcesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < settingsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 2)`
- **ctor** `getFloatLE(offset + 6)`
- **ctor** `getFloatLE(offset + 41)`
- **ctor** `getFloatLE(offset + 55)`
- **ctor** `getFloatLE(offset + 59)`
- **ctor** `getFloatLE(offset + 71)`
- **ctor** `getFloatLE(offset + 75)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 63)`
- **ctor** `getIntLE(offset + 67)`
- **ctor** `getIntLE(offset + 80)`
- **ctor** `getIntLE(offset + 84)`
- **ctor** `getIntLE(offset + 88)`
- **ctor** `getIntLE(offset + 92)`
- **ctor** `getIntLE(varPos3 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 96)`
- **ctor** `getIntLE(offset + 100)`
- **ctor** `getIntLE(offset + 80)`
- **ctor** `getIntLE(offset + 84)`
- **ctor** `getIntLE(offset + 88)`
- **ctor** `getIntLE(offset + 92)`
- **ctor** `getIntLE(offset + 96)`
- **ctor** `getIntLE(offset + 100)`
- **ctor** `getIntLE(offset + 80)`
- **ctor** `getIntLE(offset + 84)`
- **ctor** `getIntLE(offset + 88)`
- **ctor** `getIntLE(offset + 92)`
- **ctor** `getIntLE(offset + 96)`
- **ctor** `getIntLE(offset + 100)`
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
- **ctor** `hashCode(this.velocityConfig)`
- **ctor** `hashCode(this.changeVelocityType)`
- **ctor** `hashCode(this.duration)`
- **ctor** `hashCode(this.verticalClamp)`
- **ctor** `hashCode(this.waitForGround)`
- **ctor** `hashCode(this.waitForCollision)`
- **ctor** `hashCode(this.groundCheckDelay)`
- **ctor** `hashCode(this.collisionCheckDelay)`
- **ctor** `hashCode(this.groundNext)`
- **ctor** `hashCode(this.collisionNext)`
- **ctor** `hashCode(this.raycastDistance)`
- **ctor** `hashCode(this.raycastHeightOffset)`
- **ctor** `hashCode(this.raycastMode)`
- **ctor** `if(this.velocityConfig != null)`
- **ctor** `if(this.verticalClamp != null)`
- **ctor** `if(this.effects != null)`
- **ctor** `if(this.rules != null)`
- **ctor** `if(this.tags != null)`
- **ctor** `if(this.camera != null)`
- **ctor** `if(this.forces != null)`
- **ctor** `if(effectsOffset < 0)`
- **ctor** `if(settingsOffset < 0)`
- **ctor** `if(settingsCount < 0)`
- **ctor** `if(settingsCount > 4096000)`
- **ctor** `if(rulesOffset < 0)`
- **ctor** `if(tagsOffset < 0)`
- **ctor** `if(tagsCount < 0)`
- **ctor** `if(tagsCount > 4096000)`
- **ctor** `if(cameraOffset < 0)`
- **ctor** `if(forcesOffset < 0)`
- **ctor** `if(forcesCount < 0)`
- **ctor** `if(forcesCount > 4096000)`
- **ctor** `if(this.settings != null)`
- **ctor** `if(obj instanceof ApplyForceInteraction)`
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
- **ctor** `negativeLength("Forces", forcesCount)`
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
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(effectsOffsetSlot, -1)`
- **ctor** `setIntLE(settingsOffsetSlot, -1)`
- **ctor** `setIntLE(rulesOffsetSlot, -1)`
- **ctor** `setIntLE(tagsOffsetSlot, -1)`
- **ctor** `setIntLE(cameraOffsetSlot, -1)`
- **ctor** `setIntLE(forcesOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.tags.length)`
- **ctor** `write(buf, this.forces.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.cancelOnItemChange ? 1 : 0)`
- **ctor** `writeByte(this.waitForGround ? 1 : 0)`
- **ctor** `writeByte(this.waitForCollision ? 1 : 0)`
- **ctor** `writeFloatLE(this.horizontalSpeedMultiplier)`
- **ctor** `writeFloatLE(this.runTime)`
- **ctor** `writeFloatLE(this.duration)`
- **ctor** `writeFloatLE(this.groundCheckDelay)`
- **ctor** `writeFloatLE(this.collisionCheckDelay)`
- **ctor** `writeFloatLE(this.raycastDistance)`
- **ctor** `writeFloatLE(this.raycastHeightOffset)`
- **ctor** `writeIntLE(this.next)`
- **ctor** `writeIntLE(this.failed)`
- **ctor** `writeIntLE(this.groundNext)`
- **ctor** `writeIntLE(this.collisionNext)`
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
- **ctor** `writeZero(21)`
- **ctor** `writeZero(8)`

