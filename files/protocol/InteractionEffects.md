# protocol/InteractionEffects.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/InteractionEffects.java`

## Types

### class `InteractionEffects`

```java
public class InteractionEffects
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `CameraShakeEffect cameraShake`  
  _public_
- `boolean clearAnimationOnFinish`  
  _public_
- `boolean clearSoundEventOnFinish`  
  _public_
- `InteractionEffects copy`
- `return copy`
- `int elemPos`
- `int elemPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `ModelParticle[] firstPersonParticles`  
  _public_
- `int firstPersonParticlesCount`
- `< firstPersonParticlesCount`
- `int firstPersonParticlesCount`
- `< firstPersonParticlesCount`
- `int firstPersonParticlesOffset`
- `int firstPersonParticlesOffsetSlot`
- `int firstPersonParticlesSize`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `String itemAnimationId`  
  _public_
- `int itemAnimationIdLen`
- `int itemAnimationIdLen`
- `int itemAnimationIdOffset`
- `int itemAnimationIdOffsetSlot`
- `String itemPlayerAnimationsId`  
  _public_
- `int itemPlayerAnimationsIdLen`
- `int itemPlayerAnimationsIdLen`
- `int itemPlayerAnimationsIdOffset`
- `int itemPlayerAnimationsIdOffsetSlot`
- `int localSoundEventIndex`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `MovementEffects movementEffects`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `InteractionEffects obj`
- `return obj`
- `InteractionEffects other`
- `ModelParticle[] particles`  
  _public_
- `int particlesCount`
- `< particlesCount`
- `int particlesCount`
- `< particlesCount`
- `int particlesOffset`
- `int particlesOffsetSlot`
- `int particlesSize`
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
- `int size`
- `return size`
- `int sl`
- `int sl`
- `float startDelay`  
  _public_
- `int startPos`
- `ValidationResult structResult`
- `ValidationResult structResult`
- `ValidationResult structResult`
- `ModelTrail[] trails`  
  _public_
- `int trailsCount`
- `< trailsCount`
- `int trailsCount`
- `< trailsCount`
- `int trailsOffset`
- `int trailsOffsetSlot`
- `int trailsSize`
- `return true`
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
- `boolean waitForAnimationToFinish`  
  _public_
- `int worldSoundEventIndex`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("Particles", particlesCount, 4096000)`
- **ctor** `arrayTooLong("FirstPersonParticles", firstPersonParticlesCount, 4096000)`
- **ctor** `arrayTooLong("Trails", trailsCount, 4096000)`
- **ctor** `arrayTooLong("Particles", this.particles.length, 4096000)`
- **ctor** `arrayTooLong("FirstPersonParticles", this.firstPersonParticles.length, 4096000)`
- **ctor** `arrayTooLong("Trails", this.trails.length, 4096000)`
- **method** `InteractionEffects clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `InteractionEffects deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 12)`
- **ctor** `deserialize(buf, offset + 21)`
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 52 bytes")`
- **ctor** `error("Invalid offset for Particles")`
- **ctor** `error("Offset out of bounds for Particles")`
- **ctor** `error("Invalid array count for Particles")`
- **ctor** `error("Particles exceeds max length 4096000")`
- **ctor** `error("Invalid offset for FirstPersonParticles")`
- **ctor** `error("Offset out of bounds for FirstPersonParticles")`
- **ctor** `error("Invalid array count for FirstPersonParticles")`
- **ctor** `error("FirstPersonParticles exceeds max length 4096000")`
- **ctor** `error("Invalid offset for Trails")`
- **ctor** `error("Offset out of bounds for Trails")`
- **ctor** `error("Invalid array count for Trails")`
- **ctor** `error("Trails exceeds max length 4096000")`
- **ctor** `error("Invalid offset for ItemPlayerAnimationsId")`
- **ctor** `error("Offset out of bounds for ItemPlayerAnimationsId")`
- **ctor** `error("Invalid string length for ItemPlayerAnimationsId")`
- **ctor** `error("ItemPlayerAnimationsId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ItemPlayerAnimationsId")`
- **ctor** `error("Invalid offset for ItemAnimationId")`
- **ctor** `error("Offset out of bounds for ItemAnimationId")`
- **ctor** `error("Invalid string length for ItemAnimationId")`
- **ctor** `error("ItemAnimationId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ItemAnimationId")`
- **ctor** `for(int i = 0; i < particlesCount; i++)`
- **ctor** `for(int i = 0; i < firstPersonParticlesCount; i++)`
- **ctor** `for(int i = 0; i < trailsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < particlesCount; i++)`
- **ctor** `for(int i = 0; i < firstPersonParticlesCount; i++)`
- **ctor** `for(int i = 0; i < trailsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 28)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 32)`
- **ctor** `getIntLE(offset + 36)`
- **ctor** `getIntLE(offset + 40)`
- **ctor** `getIntLE(offset + 44)`
- **ctor** `getIntLE(offset + 48)`
- **ctor** `getIntLE(offset + 32)`
- **ctor** `getIntLE(offset + 36)`
- **ctor** `getIntLE(offset + 40)`
- **ctor** `getIntLE(offset + 44)`
- **ctor** `getIntLE(offset + 48)`
- **ctor** `getIntLE(offset + 32)`
- **ctor** `getIntLE(offset + 36)`
- **ctor** `getIntLE(offset + 40)`
- **ctor** `getIntLE(offset + 44)`
- **ctor** `getIntLE(offset + 48)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.worldSoundEventIndex)`
- **ctor** `hashCode(this.localSoundEventIndex)`
- **ctor** `hashCode(this.waitForAnimationToFinish)`
- **ctor** `hashCode(this.itemPlayerAnimationsId)`
- **ctor** `hashCode(this.itemAnimationId)`
- **ctor** `hashCode(this.clearAnimationOnFinish)`
- **ctor** `hashCode(this.clearSoundEventOnFinish)`
- **ctor** `hashCode(this.cameraShake)`
- **ctor** `hashCode(this.movementEffects)`
- **ctor** `hashCode(this.startDelay)`
- **ctor** `if(this.cameraShake != null)`
- **ctor** `if(this.movementEffects != null)`
- **ctor** `if(this.particles != null)`
- **ctor** `if(this.firstPersonParticles != null)`
- **ctor** `if(this.trails != null)`
- **ctor** `if(this.itemPlayerAnimationsId != null)`
- **ctor** `if(this.itemAnimationId != null)`
- **ctor** `if(this.particles != null)`
- **ctor** `if(this.firstPersonParticles != null)`
- **ctor** `if(this.trails != null)`
- **ctor** `if(particlesOffset < 0)`
- **ctor** `if(particlesCount < 0)`
- **ctor** `if(particlesCount > 4096000)`
- **ctor** `if(firstPersonParticlesOffset < 0)`
- **ctor** `if(firstPersonParticlesCount < 0)`
- **ctor** `if(firstPersonParticlesCount > 4096000)`
- **ctor** `if(trailsOffset < 0)`
- **ctor** `if(trailsCount < 0)`
- **ctor** `if(trailsCount > 4096000)`
- **ctor** `if(itemPlayerAnimationsIdOffset < 0)`
- **ctor** `if(itemPlayerAnimationsIdLen < 0)`
- **ctor** `if(itemPlayerAnimationsIdLen > 4096000)`
- **ctor** `if(itemAnimationIdOffset < 0)`
- **ctor** `if(itemAnimationIdLen < 0)`
- **ctor** `if(itemAnimationIdLen > 4096000)`
- **ctor** `if(obj instanceof InteractionEffects)`
- **method** `public InteractionEffects(@Nullable ModelParticle[] particles, @Nullable ModelParticle[] firstPersonParticles, int worldSoundEventIndex, int localSoundEventIndex, @Nullable ModelTrail[] trails, boolean waitForAnimationToFinish, @Nullable String itemPlayerAnimationsId, @Nullable String itemAnimationId, boolean clearAnimationOnFinish, boolean clearSoundEventOnFinish, @Nullable CameraShakeEffect cameraShake, @Nullable MovementEffects movementEffects, float startDelay)`
- **method** `public InteractionEffects(@Nonnull InteractionEffects other)`
- **method** `new InteractionEffects()`
- **method** `new InteractionEffects()`
- **method** `public InteractionEffects()`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buf, pos2)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Particles", particlesCount)`
- **ctor** `negativeLength("FirstPersonParticles", firstPersonParticlesCount)`
- **ctor** `negativeLength("Trails", trailsCount)`
- **ctor** `negativeLength("ItemPlayerAnimationsId", itemPlayerAnimationsIdLen)`
- **ctor** `negativeLength("ItemAnimationId", itemAnimationIdLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, varPos4)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buf, pos4)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos3, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos4, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(particlesOffsetSlot, -1)`
- **ctor** `setIntLE(firstPersonParticlesOffsetSlot, -1)`
- **ctor** `setIntLE(trailsOffsetSlot, -1)`
- **ctor** `setIntLE(itemPlayerAnimationsIdOffsetSlot, -1)`
- **ctor** `setIntLE(itemAnimationIdOffsetSlot, -1)`
- **ctor** `stringSize(this.itemPlayerAnimationsId)`
- **ctor** `stringSize(this.itemAnimationId)`
- **ctor** `stringTooLong("ItemPlayerAnimationsId", itemPlayerAnimationsIdLen, 4096000)`
- **ctor** `stringTooLong("ItemAnimationId", itemAnimationIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.particles.length)`
- **ctor** `write(buf, this.firstPersonParticles.length)`
- **ctor** `write(buf, this.trails.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.waitForAnimationToFinish ? 1 : 0)`
- **ctor** `writeByte(this.clearAnimationOnFinish ? 1 : 0)`
- **ctor** `writeByte(this.clearSoundEventOnFinish ? 1 : 0)`
- **ctor** `writeFloatLE(this.startDelay)`
- **ctor** `writeIntLE(this.worldSoundEventIndex)`
- **ctor** `writeIntLE(this.localSoundEventIndex)`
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
- **ctor** `writeVarString(buf, this.itemPlayerAnimationsId, 4096000)`
- **ctor** `writeVarString(buf, this.itemAnimationId, 4096000)`
- **ctor** `writeZero(9)`
- **ctor** `writeZero(7)`

