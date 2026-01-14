# protocol/ApplicationEffects.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ApplicationEffects.java`

## Types

### class `ApplicationEffects`

```java
public class ApplicationEffects
```

#### Fields

- `AbilityEffects abilityEffects`  
  _public_
- `int abilityEffectsOffset`
- `int abilityEffectsOffsetSlot`
- `ValidationResult abilityEffectsResult`
- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `ApplicationEffects copy`
- `return copy`
- `int elemPos`
- `int elemPos`
- `String entityAnimationId`  
  _public_
- `int entityAnimationIdLen`
- `int entityAnimationIdLen`
- `int entityAnimationIdOffset`
- `int entityAnimationIdOffsetSlot`
- `Color entityBottomTint`  
  _public_
- `Color entityTopTint`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `int fieldOffset5`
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
- `float horizontalSpeedMultiplier`  
  _public_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `String modelVFXId`  
  _public_
- `int modelVFXIdLen`
- `int modelVFXIdLen`
- `int modelVFXIdOffset`
- `int modelVFXIdOffsetSlot`
- `float mouseSensitivityAdjustmentDuration`  
  _public_
- `float mouseSensitivityAdjustmentTarget`  
  _public_
- `MovementEffects movementEffects`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `ApplicationEffects obj`
- `return obj`
- `ApplicationEffects other`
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
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `int pos4`
- `int pos5`
- `int result`
- `return result`
- `String screenEffect`  
  _public_
- `int screenEffectLen`
- `int screenEffectLen`
- `int screenEffectOffset`
- `int screenEffectOffsetSlot`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int soundEventIndexLocal`  
  _public_
- `int soundEventIndexWorld`  
  _public_
- `int startPos`
- `ValidationResult structResult`
- `ValidationResult structResult`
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

- **method** `public ApplicationEffects(@Nullable Color entityBottomTint, @Nullable Color entityTopTint, @Nullable String entityAnimationId, @Nullable ModelParticle[] particles, @Nullable ModelParticle[] firstPersonParticles, @Nullable String screenEffect, float horizontalSpeedMultiplier, int soundEventIndexLocal, int soundEventIndexWorld, @Nullable String modelVFXId, @Nullable MovementEffects movementEffects, float mouseSensitivityAdjustmentTarget, float mouseSensitivityAdjustmentDuration, @Nullable AbilityEffects abilityEffects)`
- **method** `public ApplicationEffects()`
- **method** `public ApplicationEffects(@Nonnull ApplicationEffects other)`
- **method** `new ApplicationEffects()`
- **method** `new ApplicationEffects()`
- **ctor** `arrayTooLong("Particles", particlesCount, 4096000)`
- **ctor** `arrayTooLong("FirstPersonParticles", firstPersonParticlesCount, 4096000)`
- **ctor** `arrayTooLong("Particles", this.particles.length, 4096000)`
- **ctor** `arrayTooLong("FirstPersonParticles", this.firstPersonParticles.length, 4096000)`
- **method** `ApplicationEffects clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buf, pos5)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `ApplicationEffects deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 2)`
- **ctor** `deserialize(buf, offset + 5)`
- **ctor** `deserialize(buf, offset + 20)`
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, varPos5)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 59 bytes")`
- **ctor** `error("Invalid offset for EntityAnimationId")`
- **ctor** `error("Offset out of bounds for EntityAnimationId")`
- **ctor** `error("Invalid string length for EntityAnimationId")`
- **ctor** `error("EntityAnimationId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading EntityAnimationId")`
- **ctor** `error("Invalid offset for Particles")`
- **ctor** `error("Offset out of bounds for Particles")`
- **ctor** `error("Invalid array count for Particles")`
- **ctor** `error("Particles exceeds max length 4096000")`
- **ctor** `error("Invalid offset for FirstPersonParticles")`
- **ctor** `error("Offset out of bounds for FirstPersonParticles")`
- **ctor** `error("Invalid array count for FirstPersonParticles")`
- **ctor** `error("FirstPersonParticles exceeds max length 4096000")`
- **ctor** `error("Invalid offset for ScreenEffect")`
- **ctor** `error("Offset out of bounds for ScreenEffect")`
- **ctor** `error("Invalid string length for ScreenEffect")`
- **ctor** `error("ScreenEffect exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ScreenEffect")`
- **ctor** `error("Invalid offset for ModelVFXId")`
- **ctor** `error("Offset out of bounds for ModelVFXId")`
- **ctor** `error("Invalid string length for ModelVFXId")`
- **ctor** `error("ModelVFXId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ModelVFXId")`
- **ctor** `error("Invalid offset for AbilityEffects")`
- **ctor** `error("Offset out of bounds for AbilityEffects")`
- **ctor** `for(int i = 0; i < particlesCount; i++)`
- **ctor** `for(int i = 0; i < firstPersonParticlesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < particlesCount; i++)`
- **ctor** `for(int i = 0; i < firstPersonParticlesCount; i++)`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 27)`
- **ctor** `getFloatLE(offset + 31)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 16)`
- **ctor** `getIntLE(offset + 35)`
- **ctor** `getIntLE(offset + 39)`
- **ctor** `getIntLE(offset + 43)`
- **ctor** `getIntLE(offset + 47)`
- **ctor** `getIntLE(offset + 51)`
- **ctor** `getIntLE(offset + 55)`
- **ctor** `getIntLE(offset + 35)`
- **ctor** `getIntLE(offset + 39)`
- **ctor** `getIntLE(offset + 43)`
- **ctor** `getIntLE(offset + 47)`
- **ctor** `getIntLE(offset + 51)`
- **ctor** `getIntLE(offset + 55)`
- **ctor** `getIntLE(offset + 35)`
- **ctor** `getIntLE(offset + 39)`
- **ctor** `getIntLE(offset + 43)`
- **ctor** `getIntLE(offset + 47)`
- **ctor** `getIntLE(offset + 51)`
- **ctor** `getIntLE(offset + 55)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.entityBottomTint)`
- **ctor** `hashCode(this.entityTopTint)`
- **ctor** `hashCode(this.entityAnimationId)`
- **ctor** `hashCode(this.screenEffect)`
- **ctor** `hashCode(this.horizontalSpeedMultiplier)`
- **ctor** `hashCode(this.soundEventIndexLocal)`
- **ctor** `hashCode(this.soundEventIndexWorld)`
- **ctor** `hashCode(this.modelVFXId)`
- **ctor** `hashCode(this.movementEffects)`
- **ctor** `hashCode(this.mouseSensitivityAdjustmentTarget)`
- **ctor** `hashCode(this.mouseSensitivityAdjustmentDuration)`
- **ctor** `hashCode(this.abilityEffects)`
- **ctor** `if(this.entityBottomTint != null)`
- **ctor** `if(this.entityTopTint != null)`
- **ctor** `if(this.movementEffects != null)`
- **ctor** `if(this.entityAnimationId != null)`
- **ctor** `if(this.particles != null)`
- **ctor** `if(this.firstPersonParticles != null)`
- **ctor** `if(this.screenEffect != null)`
- **ctor** `if(this.modelVFXId != null)`
- **ctor** `if(this.abilityEffects != null)`
- **ctor** `if(this.particles != null)`
- **ctor** `if(this.firstPersonParticles != null)`
- **ctor** `if(entityAnimationIdOffset < 0)`
- **ctor** `if(entityAnimationIdLen < 0)`
- **ctor** `if(entityAnimationIdLen > 4096000)`
- **ctor** `if(particlesOffset < 0)`
- **ctor** `if(particlesCount < 0)`
- **ctor** `if(particlesCount > 4096000)`
- **ctor** `if(firstPersonParticlesOffset < 0)`
- **ctor** `if(firstPersonParticlesCount < 0)`
- **ctor** `if(firstPersonParticlesCount > 4096000)`
- **ctor** `if(screenEffectOffset < 0)`
- **ctor** `if(screenEffectLen < 0)`
- **ctor** `if(screenEffectLen > 4096000)`
- **ctor** `if(modelVFXIdOffset < 0)`
- **ctor** `if(modelVFXIdLen < 0)`
- **ctor** `if(modelVFXIdLen > 4096000)`
- **ctor** `if(abilityEffectsOffset < 0)`
- **ctor** `if(obj instanceof ApplicationEffects)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buf, pos2)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("EntityAnimationId", entityAnimationIdLen)`
- **ctor** `negativeLength("Particles", particlesCount)`
- **ctor** `negativeLength("FirstPersonParticles", firstPersonParticlesCount)`
- **ctor** `negativeLength("ScreenEffect", screenEffectLen)`
- **ctor** `negativeLength("ModelVFXId", modelVFXIdLen)`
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
- **ctor** `readBytes(buf, offset, 2)`
- **ctor** `readBytes(buf, offset, 2)`
- **ctor** `readBytes(buffer, offset, 2)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos3, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos4, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(entityAnimationIdOffsetSlot, -1)`
- **ctor** `setIntLE(particlesOffsetSlot, -1)`
- **ctor** `setIntLE(firstPersonParticlesOffsetSlot, -1)`
- **ctor** `setIntLE(screenEffectOffsetSlot, -1)`
- **ctor** `setIntLE(modelVFXIdOffsetSlot, -1)`
- **ctor** `setIntLE(abilityEffectsOffsetSlot, -1)`
- **ctor** `stringSize(this.entityAnimationId)`
- **ctor** `stringSize(this.screenEffect)`
- **ctor** `stringSize(this.modelVFXId)`
- **ctor** `stringTooLong("EntityAnimationId", entityAnimationIdLen, 4096000)`
- **ctor** `stringTooLong("ScreenEffect", screenEffectLen, 4096000)`
- **ctor** `stringTooLong("ModelVFXId", modelVFXIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.particles.length)`
- **ctor** `write(buf, this.firstPersonParticles.length)`
- **ctor** `writeBytes(nullBits)`
- **ctor** `writeFloatLE(this.horizontalSpeedMultiplier)`
- **ctor** `writeFloatLE(this.mouseSensitivityAdjustmentTarget)`
- **ctor** `writeFloatLE(this.mouseSensitivityAdjustmentDuration)`
- **ctor** `writeIntLE(this.soundEventIndexLocal)`
- **ctor** `writeIntLE(this.soundEventIndexWorld)`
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
- **ctor** `writeVarString(buf, this.entityAnimationId, 4096000)`
- **ctor** `writeVarString(buf, this.screenEffect, 4096000)`
- **ctor** `writeVarString(buf, this.modelVFXId, 4096000)`
- **ctor** `writeZero(3)`
- **ctor** `writeZero(3)`
- **ctor** `writeZero(7)`

