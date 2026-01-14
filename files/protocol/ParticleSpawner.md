# protocol/ParticleSpawner.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ParticleSpawner.java`

## Types

### class `ParticleSpawner`

```java
public class ParticleSpawner
```

#### Fields

- `int arrLen`
- `< arrLen`
- `ParticleAttractor[] attractors`  
  _public_
- `int attractorsCount`
- `< attractorsCount`
- `int attractorsCount`
- `int attractorsOffset`
- `int attractorsOffsetSlot`
- `float cameraOffset`  
  _public_
- `ParticleSpawner copy`
- `return copy`
- `int elemPos`
- `RangeVector3f emitOffset`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `InitialVelocity initialVelocity`  
  _public_
- `IntersectionHighlight intersectionHighlight`  
  _public_
- `boolean isLowRes`  
  _public_
- `float lifeSpan`  
  _public_
- `float lightInfluence`  
  _public_
- `boolean linearFiltering`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int maxConcurrentParticles`  
  _public_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `ParticleSpawner obj`
- `return obj`
- `ParticleSpawner other`
- `Particle particle`  
  _public_
- `ParticleCollision particleCollision`  
  _public_
- `Rangef particleLifeSpan`  
  _public_
- `int particleOffset`
- `int particleOffsetSlot`
- `ValidationResult particleResult`
- `boolean particleRotateWithSpawner`  
  _public_
- `ParticleRotationInfluence particleRotationInfluence`  
  _public_
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `FXRenderMode renderMode`  
  _public_
- `int result`
- `return result`
- `EmitShape shape`  
  _public_
- `int size`
- `return size`
- `int sl`
- `boolean spawnBurst`  
  _public_
- `Rangef spawnRate`  
  _public_
- `int startPos`
- `Range totalParticles`  
  _public_
- `float trailSpawnerPositionMultiplier`  
  _public_
- `float trailSpawnerRotationMultiplier`  
  _public_
- `return true`
- `boolean useEmitDirection`  
  _public_
- `UVMotion uvMotion`  
  _public_
- `int uvMotionOffset`
- `int uvMotionOffsetSlot`
- `ValidationResult uvMotionResult`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`
- `float velocityStretchMultiplier`  
  _public_
- `Rangef waveDelay`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("Attractors", attractorsCount, 4096000)`
- **ctor** `arrayTooLong("Attractors", this.attractors.length, 4096000)`
- **method** `ParticleSpawner clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buf, pos3)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `ParticleSpawner deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 3)`
- **ctor** `deserialize(buf, offset + 37)`
- **ctor** `deserialize(buf, offset + 46)`
- **ctor** `deserialize(buf, offset + 54)`
- **ctor** `deserialize(buf, offset + 66)`
- **ctor** `deserialize(buf, offset + 106)`
- **ctor** `deserialize(buf, offset + 115)`
- **ctor** `deserialize(buf, offset + 123)`
- **ctor** `deserialize(buf, varPos1)`
- **ctor** `deserialize(buf, varPos2)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 147 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Particle")`
- **ctor** `error("Offset out of bounds for Particle")`
- **ctor** `error("Invalid offset for UvMotion")`
- **ctor** `error("Offset out of bounds for UvMotion")`
- **ctor** `error("Invalid offset for Attractors")`
- **ctor** `error("Offset out of bounds for Attractors")`
- **ctor** `error("Invalid array count for Attractors")`
- **ctor** `error("Attractors exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Attractors")`
- **ctor** `for(int i = 0; i < attractorsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `getFloatLE(offset + 28)`
- **ctor** `getFloatLE(offset + 33)`
- **ctor** `getFloatLE(offset + 91)`
- **ctor** `getFloatLE(offset + 98)`
- **ctor** `getFloatLE(offset + 102)`
- **ctor** `getFloatLE(offset + 110)`
- **ctor** `getIntLE(offset + 62)`
- **ctor** `getIntLE(offset + 131)`
- **ctor** `getIntLE(offset + 135)`
- **ctor** `getIntLE(offset + 139)`
- **ctor** `getIntLE(offset + 143)`
- **ctor** `getIntLE(offset + 131)`
- **ctor** `getIntLE(offset + 135)`
- **ctor** `getIntLE(offset + 139)`
- **ctor** `getIntLE(offset + 143)`
- **ctor** `getIntLE(offset + 131)`
- **ctor** `getIntLE(offset + 135)`
- **ctor** `getIntLE(offset + 139)`
- **ctor** `getIntLE(offset + 143)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.id)`
- **ctor** `hashCode(this.particle)`
- **ctor** `hashCode(this.shape)`
- **ctor** `hashCode(this.emitOffset)`
- **ctor** `hashCode(this.cameraOffset)`
- **ctor** `hashCode(this.useEmitDirection)`
- **ctor** `hashCode(this.lifeSpan)`
- **ctor** `hashCode(this.spawnRate)`
- **ctor** `hashCode(this.spawnBurst)`
- **ctor** `hashCode(this.waveDelay)`
- **ctor** `hashCode(this.totalParticles)`
- **ctor** `hashCode(this.maxConcurrentParticles)`
- **ctor** `hashCode(this.initialVelocity)`
- **ctor** `hashCode(this.velocityStretchMultiplier)`
- **ctor** `hashCode(this.particleRotationInfluence)`
- **ctor** `hashCode(this.particleRotateWithSpawner)`
- **ctor** `hashCode(this.isLowRes)`
- **ctor** `hashCode(this.trailSpawnerPositionMultiplier)`
- **ctor** `hashCode(this.trailSpawnerRotationMultiplier)`
- **ctor** `hashCode(this.particleCollision)`
- **ctor** `hashCode(this.renderMode)`
- **ctor** `hashCode(this.lightInfluence)`
- **ctor** `hashCode(this.linearFiltering)`
- **ctor** `hashCode(this.particleLifeSpan)`
- **ctor** `hashCode(this.uvMotion)`
- **ctor** `hashCode(this.intersectionHighlight)`
- **ctor** `if(this.emitOffset != null)`
- **ctor** `if(this.spawnRate != null)`
- **ctor** `if(this.waveDelay != null)`
- **ctor** `if(this.totalParticles != null)`
- **ctor** `if(this.initialVelocity != null)`
- **ctor** `if(this.particleCollision != null)`
- **ctor** `if(this.particleLifeSpan != null)`
- **ctor** `if(this.intersectionHighlight != null)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.particle != null)`
- **ctor** `if(this.uvMotion != null)`
- **ctor** `if(this.attractors != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(particleOffset < 0)`
- **ctor** `if(uvMotionOffset < 0)`
- **ctor** `if(attractorsOffset < 0)`
- **ctor** `if(attractorsCount < 0)`
- **ctor** `if(attractorsCount > 4096000)`
- **ctor** `if(obj instanceof ParticleSpawner)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buf, pos3)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Attractors", attractorsCount)`
- **method** `public ParticleSpawner(@Nullable String id, @Nullable Particle particle, @Nonnull EmitShape shape, @Nullable RangeVector3f emitOffset, float cameraOffset, boolean useEmitDirection, float lifeSpan, @Nullable Rangef spawnRate, boolean spawnBurst, @Nullable Rangef waveDelay, @Nullable Range totalParticles, int maxConcurrentParticles, @Nullable InitialVelocity initialVelocity, float velocityStretchMultiplier, @Nonnull ParticleRotationInfluence particleRotationInfluence, boolean particleRotateWithSpawner, boolean isLowRes, float trailSpawnerPositionMultiplier, float trailSpawnerRotationMultiplier, @Nullable ParticleCollision particleCollision, @Nonnull FXRenderMode renderMode, float lightInfluence, boolean linearFiltering, @Nullable Rangef particleLifeSpan, @Nullable UVMotion uvMotion, @Nullable ParticleAttractor[] attractors, @Nullable IntersectionHighlight intersectionHighlight)`
- **method** `public ParticleSpawner(@Nonnull ParticleSpawner other)`
- **method** `new ParticleSpawner()`
- **method** `new ParticleSpawner()`
- **method** `public ParticleSpawner()`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readBytes(buf, offset, 2)`
- **ctor** `readBytes(buf, offset, 2)`
- **ctor** `readBytes(buffer, offset, 2)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(particleOffsetSlot, -1)`
- **ctor** `setIntLE(uvMotionOffsetSlot, -1)`
- **ctor** `setIntLE(attractorsOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.attractors.length)`
- **ctor** `writeByte(this.useEmitDirection ? 1 : 0)`
- **ctor** `writeByte(this.spawnBurst ? 1 : 0)`
- **ctor** `writeByte(this.particleRotateWithSpawner ? 1 : 0)`
- **ctor** `writeByte(this.isLowRes ? 1 : 0)`
- **ctor** `writeByte(this.linearFiltering ? 1 : 0)`
- **ctor** `writeBytes(nullBits)`
- **ctor** `writeFloatLE(this.cameraOffset)`
- **ctor** `writeFloatLE(this.lifeSpan)`
- **ctor** `writeFloatLE(this.velocityStretchMultiplier)`
- **ctor** `writeFloatLE(this.trailSpawnerPositionMultiplier)`
- **ctor** `writeFloatLE(this.trailSpawnerRotationMultiplier)`
- **ctor** `writeFloatLE(this.lightInfluence)`
- **ctor** `writeIntLE(this.maxConcurrentParticles)`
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
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeZero(25)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(25)`
- **ctor** `writeZero(3)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(8)`

