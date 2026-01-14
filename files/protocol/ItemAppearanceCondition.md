# protocol/ItemAppearanceCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemAppearanceCondition.java`

## Types

### class `ItemAppearanceCondition`

```java
public class ItemAppearanceCondition
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `FloatRange condition`  
  _public_
- `ValueType conditionValueType`  
  _public_
- `ItemAppearanceCondition copy`
- `return copy`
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
- `int localSoundEventId`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `String model`  
  _public_
- `int modelLen`
- `int modelLen`
- `int modelOffset`
- `int modelOffsetSlot`
- `String modelVFXId`  
  _public_
- `int modelVFXIdLen`
- `int modelVFXIdLen`
- `int modelVFXIdOffset`
- `int modelVFXIdOffsetSlot`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ItemAppearanceCondition obj`
- `return obj`
- `ItemAppearanceCondition other`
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
- `int sl`
- `int startPos`
- `ValidationResult structResult`
- `ValidationResult structResult`
- `String texture`  
  _public_
- `int textureLen`
- `int textureLen`
- `int textureOffset`
- `int textureOffsetSlot`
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
- `int worldSoundEventId`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("Particles", particlesCount, 4096000)`
- **ctor** `arrayTooLong("FirstPersonParticles", firstPersonParticlesCount, 4096000)`
- **ctor** `arrayTooLong("Particles", this.particles.length, 4096000)`
- **ctor** `arrayTooLong("FirstPersonParticles", this.firstPersonParticles.length, 4096000)`
- **method** `ItemAppearanceCondition clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `ItemAppearanceCondition deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 38 bytes")`
- **ctor** `error("Invalid offset for Particles")`
- **ctor** `error("Offset out of bounds for Particles")`
- **ctor** `error("Invalid array count for Particles")`
- **ctor** `error("Particles exceeds max length 4096000")`
- **ctor** `error("Invalid offset for FirstPersonParticles")`
- **ctor** `error("Offset out of bounds for FirstPersonParticles")`
- **ctor** `error("Invalid array count for FirstPersonParticles")`
- **ctor** `error("FirstPersonParticles exceeds max length 4096000")`
- **ctor** `error("Invalid offset for Model")`
- **ctor** `error("Offset out of bounds for Model")`
- **ctor** `error("Invalid string length for Model")`
- **ctor** `error("Model exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Model")`
- **ctor** `error("Invalid offset for Texture")`
- **ctor** `error("Offset out of bounds for Texture")`
- **ctor** `error("Invalid string length for Texture")`
- **ctor** `error("Texture exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Texture")`
- **ctor** `error("Invalid offset for ModelVFXId")`
- **ctor** `error("Offset out of bounds for ModelVFXId")`
- **ctor** `error("Invalid string length for ModelVFXId")`
- **ctor** `error("ModelVFXId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ModelVFXId")`
- **ctor** `for(int i = 0; i < particlesCount; i++)`
- **ctor** `for(int i = 0; i < firstPersonParticlesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < particlesCount; i++)`
- **ctor** `for(int i = 0; i < firstPersonParticlesCount; i++)`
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
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 30)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 30)`
- **ctor** `getIntLE(offset + 34)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.model)`
- **ctor** `hashCode(this.texture)`
- **ctor** `hashCode(this.modelVFXId)`
- **ctor** `hashCode(this.condition)`
- **ctor** `hashCode(this.conditionValueType)`
- **ctor** `hashCode(this.localSoundEventId)`
- **ctor** `hashCode(this.worldSoundEventId)`
- **ctor** `if(this.condition != null)`
- **ctor** `if(this.particles != null)`
- **ctor** `if(this.firstPersonParticles != null)`
- **ctor** `if(this.model != null)`
- **ctor** `if(this.texture != null)`
- **ctor** `if(this.modelVFXId != null)`
- **ctor** `if(this.particles != null)`
- **ctor** `if(this.firstPersonParticles != null)`
- **ctor** `if(particlesOffset < 0)`
- **ctor** `if(particlesCount < 0)`
- **ctor** `if(particlesCount > 4096000)`
- **ctor** `if(firstPersonParticlesOffset < 0)`
- **ctor** `if(firstPersonParticlesCount < 0)`
- **ctor** `if(firstPersonParticlesCount > 4096000)`
- **ctor** `if(modelOffset < 0)`
- **ctor** `if(modelLen < 0)`
- **ctor** `if(modelLen > 4096000)`
- **ctor** `if(textureOffset < 0)`
- **ctor** `if(textureLen < 0)`
- **ctor** `if(textureLen > 4096000)`
- **ctor** `if(modelVFXIdOffset < 0)`
- **ctor** `if(modelVFXIdLen < 0)`
- **ctor** `if(modelVFXIdLen > 4096000)`
- **ctor** `if(obj instanceof ItemAppearanceCondition)`
- **method** `public ItemAppearanceCondition(@Nullable ModelParticle[] particles, @Nullable ModelParticle[] firstPersonParticles, @Nullable String model, @Nullable String texture, @Nullable String modelVFXId, @Nullable FloatRange condition, @Nonnull ValueType conditionValueType, int localSoundEventId, int worldSoundEventId)`
- **method** `public ItemAppearanceCondition(@Nonnull ItemAppearanceCondition other)`
- **method** `new ItemAppearanceCondition()`
- **method** `new ItemAppearanceCondition()`
- **method** `public ItemAppearanceCondition()`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Particles", particlesCount)`
- **ctor** `negativeLength("FirstPersonParticles", firstPersonParticlesCount)`
- **ctor** `negativeLength("Model", modelLen)`
- **ctor** `negativeLength("Texture", textureLen)`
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
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos3, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos4, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(particlesOffsetSlot, -1)`
- **ctor** `setIntLE(firstPersonParticlesOffsetSlot, -1)`
- **ctor** `setIntLE(modelOffsetSlot, -1)`
- **ctor** `setIntLE(textureOffsetSlot, -1)`
- **ctor** `setIntLE(modelVFXIdOffsetSlot, -1)`
- **ctor** `stringSize(this.model)`
- **ctor** `stringSize(this.texture)`
- **ctor** `stringSize(this.modelVFXId)`
- **ctor** `stringTooLong("Model", modelLen, 4096000)`
- **ctor** `stringTooLong("Texture", textureLen, 4096000)`
- **ctor** `stringTooLong("ModelVFXId", modelVFXIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.particles.length)`
- **ctor** `write(buf, this.firstPersonParticles.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.localSoundEventId)`
- **ctor** `writeIntLE(this.worldSoundEventId)`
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
- **ctor** `writeVarString(buf, this.model, 4096000)`
- **ctor** `writeVarString(buf, this.texture, 4096000)`
- **ctor** `writeVarString(buf, this.modelVFXId, 4096000)`
- **ctor** `writeZero(8)`

