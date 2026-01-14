# protocol/ParticleSpawnerGroup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ParticleSpawnerGroup.java`

## Types

### class `ParticleSpawnerGroup`

```java
public class ParticleSpawnerGroup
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
- `ParticleSpawnerGroup copy`
- `return copy`
- `int elemPos`
- `RangeVector3f emitOffset`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean fixedRotation`  
  _public_
- `int i`
- `int i`
- `InitialVelocity initialVelocity`  
  _public_
- `Rangef lifeSpan`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int maxConcurrent`  
  _public_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `ParticleSpawnerGroup obj`
- `return obj`
- `ParticleSpawnerGroup other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `Vector3f positionOffset`  
  _public_
- `int result`
- `return result`
- `Direction rotationOffset`  
  _public_
- `int size`
- `return size`
- `int sl`
- `String spawnerId`  
  _public_
- `int spawnerIdLen`
- `int spawnerIdLen`
- `int spawnerIdOffset`
- `int spawnerIdOffsetSlot`
- `Rangef spawnRate`  
  _public_
- `float startDelay`  
  _public_
- `int startPos`
- `int totalSpawners`  
  _public_
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `Rangef waveDelay`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("Attractors", attractorsCount, 4096000)`
- **ctor** `arrayTooLong("Attractors", this.attractors.length, 4096000)`
- **method** `ParticleSpawnerGroup clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **method** `int computeSize()`  
  _public_
- **method** `ParticleSpawnerGroup deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 2)`
- **ctor** `deserialize(buf, offset + 14)`
- **ctor** `deserialize(buf, offset + 31)`
- **ctor** `deserialize(buf, offset + 39)`
- **ctor** `deserialize(buf, offset + 55)`
- **ctor** `deserialize(buf, offset + 80)`
- **ctor** `deserialize(buf, offset + 105)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 121 bytes")`
- **ctor** `error("Invalid offset for SpawnerId")`
- **ctor** `error("Offset out of bounds for SpawnerId")`
- **ctor** `error("Invalid string length for SpawnerId")`
- **ctor** `error("SpawnerId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading SpawnerId")`
- **ctor** `error("Invalid offset for Attractors")`
- **ctor** `error("Offset out of bounds for Attractors")`
- **ctor** `error("Invalid array count for Attractors")`
- **ctor** `error("Attractors exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Attractors")`
- **ctor** `for(int i = 0; i < attractorsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `getFloatLE(offset + 27)`
- **ctor** `getIntLE(offset + 47)`
- **ctor** `getIntLE(offset + 51)`
- **ctor** `getIntLE(offset + 113)`
- **ctor** `getIntLE(offset + 117)`
- **ctor** `getIntLE(offset + 113)`
- **ctor** `getIntLE(offset + 117)`
- **ctor** `getIntLE(offset + 113)`
- **ctor** `getIntLE(offset + 117)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.spawnerId)`
- **ctor** `hashCode(this.positionOffset)`
- **ctor** `hashCode(this.rotationOffset)`
- **ctor** `hashCode(this.fixedRotation)`
- **ctor** `hashCode(this.startDelay)`
- **ctor** `hashCode(this.spawnRate)`
- **ctor** `hashCode(this.waveDelay)`
- **ctor** `hashCode(this.totalSpawners)`
- **ctor** `hashCode(this.maxConcurrent)`
- **ctor** `hashCode(this.initialVelocity)`
- **ctor** `hashCode(this.emitOffset)`
- **ctor** `hashCode(this.lifeSpan)`
- **ctor** `if(this.positionOffset != null)`
- **ctor** `if(this.rotationOffset != null)`
- **ctor** `if(this.spawnRate != null)`
- **ctor** `if(this.waveDelay != null)`
- **ctor** `if(this.initialVelocity != null)`
- **ctor** `if(this.emitOffset != null)`
- **ctor** `if(this.lifeSpan != null)`
- **ctor** `if(this.spawnerId != null)`
- **ctor** `if(this.attractors != null)`
- **ctor** `if(spawnerIdOffset < 0)`
- **ctor** `if(spawnerIdLen < 0)`
- **ctor** `if(spawnerIdLen > 4096000)`
- **ctor** `if(attractorsOffset < 0)`
- **ctor** `if(attractorsCount < 0)`
- **ctor** `if(attractorsCount > 4096000)`
- **ctor** `if(obj instanceof ParticleSpawnerGroup)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("SpawnerId", spawnerIdLen)`
- **ctor** `negativeLength("Attractors", attractorsCount)`
- **method** `public ParticleSpawnerGroup(@Nullable String spawnerId, @Nullable Vector3f positionOffset, @Nullable Direction rotationOffset, boolean fixedRotation, float startDelay, @Nullable Rangef spawnRate, @Nullable Rangef waveDelay, int totalSpawners, int maxConcurrent, @Nullable InitialVelocity initialVelocity, @Nullable RangeVector3f emitOffset, @Nullable Rangef lifeSpan, @Nullable ParticleAttractor[] attractors)`
- **method** `public ParticleSpawnerGroup()`
- **method** `public ParticleSpawnerGroup(@Nonnull ParticleSpawnerGroup other)`
- **method** `new ParticleSpawnerGroup()`
- **method** `new ParticleSpawnerGroup()`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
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
- **ctor** `setIntLE(spawnerIdOffsetSlot, -1)`
- **ctor** `setIntLE(attractorsOffsetSlot, -1)`
- **ctor** `stringSize(this.spawnerId)`
- **ctor** `stringTooLong("SpawnerId", spawnerIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.attractors.length)`
- **ctor** `writeByte(this.fixedRotation ? 1 : 0)`
- **ctor** `writeBytes(nullBits)`
- **ctor** `writeFloatLE(this.startDelay)`
- **ctor** `writeIntLE(this.totalSpawners)`
- **ctor** `writeIntLE(this.maxConcurrent)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.spawnerId, 4096000)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(25)`
- **ctor** `writeZero(25)`
- **ctor** `writeZero(8)`

