# protocol/Particle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Particle.java`

## Types

### class `Particle`

```java
public class Particle
```

#### Fields

- `ParticleAnimationFrame> animationFrames`
- `int animationFramesCount`
- `< animationFramesCount`
- `int animationFramesCount`
- `< animationFramesCount`
- `int animationFramesOffset`
- `int animationFramesOffsetSlot`
- `ParticleAnimationFrame collisionAnimationFrame`  
  _public_
- `Particle copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `Size frameSize`  
  _public_
- `int i`
- `int i`
- `int i`
- `ParticleAnimationFrame initialAnimationFrame`  
  _public_
- `int key`
- `ParticleAnimationFrame> m`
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
- `Particle obj`
- `return obj`
- `Particle other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `ParticleScaleRatioConstraint scaleRatioConstraint`  
  _public_
- `int size`
- `return size`
- `int sl`
- `SoftParticle softParticles`  
  _public_
- `float softParticlesFadeFactor`  
  _public_
- `int startPos`
- `String texturePath`  
  _public_
- `int texturePathLen`
- `int texturePathLen`
- `int texturePathOffset`
- `int texturePathOffsetSlot`
- `return true`
- `boolean useSpriteBlending`  
  _public_
- `ParticleUVOption uvOption`  
  _public_
- `ParticleAnimationFrame val`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `Particle clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **method** `int computeSize()`  
  _public_
- **method** `Particle deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 17)`
- **ctor** `deserialize(buf, offset + 75)`
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("AnimationFrames", animationFramesCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 141 bytes")`
- **ctor** `error("Invalid offset for TexturePath")`
- **ctor** `error("Offset out of bounds for TexturePath")`
- **ctor** `error("Invalid string length for TexturePath")`
- **ctor** `error("TexturePath exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading TexturePath")`
- **ctor** `error("Invalid offset for AnimationFrames")`
- **ctor** `error("Offset out of bounds for AnimationFrames")`
- **ctor** `error("Invalid dictionary count for AnimationFrames")`
- **ctor** `error("AnimationFrames exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < animationFramesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < animationFramesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 12)`
- **ctor** `getIntLE(offset + 133)`
- **ctor** `getIntLE(offset + 137)`
- **ctor** `getIntLE(dictPos)`
- **ctor** `getIntLE(offset + 133)`
- **ctor** `getIntLE(offset + 137)`
- **ctor** `getIntLE(offset + 133)`
- **ctor** `getIntLE(offset + 137)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.frameSize != null)`
- **ctor** `if(this.initialAnimationFrame != null)`
- **ctor** `if(this.collisionAnimationFrame != null)`
- **ctor** `if(this.texturePath != null)`
- **ctor** `if(texturePathOffset < 0)`
- **ctor** `if(texturePathLen < 0)`
- **ctor** `if(texturePathLen > 4096000)`
- **ctor** `if(animationFramesOffset < 0)`
- **ctor** `if(animationFramesCount < 0)`
- **ctor** `if(animationFramesCount > 4096000)`
- **ctor** `if(this.animationFrames != null)`
- **ctor** `if(obj instanceof Particle)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("TexturePath", texturePathLen)`
- **ctor** `negativeLength("AnimationFrames", animationFramesCount)`
- **method** `public Particle(@Nullable String texturePath, @Nullable Size frameSize, @Nonnull ParticleUVOption uvOption, @Nonnull ParticleScaleRatioConstraint scaleRatioConstraint, @Nonnull SoftParticle softParticles, float softParticlesFadeFactor, boolean useSpriteBlending, @Nullable ParticleAnimationFrame initialAnimationFrame, @Nullable ParticleAnimationFrame collisionAnimationFrame, @Nullable Map<Integer, ParticleAnimationFrame> animationFrames)`
- **method** `public Particle(@Nonnull Particle other)`
- **method** `new Particle()`
- **method** `new Particle()`
- **method** `public Particle()`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(texturePathOffsetSlot, -1)`
- **ctor** `setIntLE(animationFramesOffsetSlot, -1)`
- **ctor** `stringSize(this.texturePath)`
- **ctor** `stringTooLong("TexturePath", texturePathLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.useSpriteBlending ? 1 : 0)`
- **ctor** `writeFloatLE(this.softParticlesFadeFactor)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.texturePath, 4096000)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(58)`
- **ctor** `writeZero(58)`

