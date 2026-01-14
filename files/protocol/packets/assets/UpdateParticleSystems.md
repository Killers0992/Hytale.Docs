# protocol/packets/assets/UpdateParticleSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateParticleSystems.java`

## Types

### class `UpdateParticleSystems`

```java
public class UpdateParticleSystems implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `UpdateParticleSystems copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `String key`
- `int keyLen`
- `int keyLen`
- `int keyVarLen`
- `ParticleSystem> m`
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
- `UpdateParticleSystems obj`
- `return obj`
- `UpdateParticleSystems other`
- `int PACKET_ID`  
  _final_
- `ParticleSystem> particleSystems`
- `int particleSystemsCount`
- `< particleSystemsCount`
- `int particleSystemsCount`
- `< particleSystemsCount`
- `int particleSystemsOffset`
- `int particleSystemsOffsetSlot`
- `int particleSystemsSize`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `String[] removedParticleSystems`  
  _public_
- `int removedParticleSystemsCount`
- `< removedParticleSystemsCount`
- `int removedParticleSystemsCount`
- `< removedParticleSystemsCount`
- `int removedParticleSystemsOffset`
- `int removedParticleSystemsOffsetSlot`
- `int removedParticleSystemsSize`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `int strLen`
- `int strLen`
- `int strVarLen`
- `return true`
- `UpdateType type`  
  _public_
- `ParticleSystem val`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("RemovedParticleSystems", removedParticleSystemsCount, 4096000)`
- **ctor** `arrayTooLong("RemovedParticleSystems", this.removedParticleSystems.length, 4096000)`
- **method** `UpdateParticleSystems clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateParticleSystems deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("ParticleSystems", particleSystemsCount, 4096000)`
- **ctor** `duplicateKey("particleSystems", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 10 bytes")`
- **ctor** `error("Invalid offset for ParticleSystems")`
- **ctor** `error("Offset out of bounds for ParticleSystems")`
- **ctor** `error("Invalid dictionary count for ParticleSystems")`
- **ctor** `error("ParticleSystems exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Invalid offset for RemovedParticleSystems")`
- **ctor** `error("Offset out of bounds for RemovedParticleSystems")`
- **ctor** `error("Invalid array count for RemovedParticleSystems")`
- **ctor** `error("RemovedParticleSystems exceeds max length 4096000")`
- **ctor** `error("Invalid string length in RemovedParticleSystems")`
- **ctor** `error("Buffer overflow reading string in RemovedParticleSystems")`
- **ctor** `for(int i = 0; i < particleSystemsCount; i++)`
- **ctor** `for(int i = 0; i < removedParticleSystemsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < particleSystemsCount; i++)`
- **ctor** `for(int i = 0; i < removedParticleSystemsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.type)`
- **ctor** `hashCode(this.particleSystems)`
- **ctor** `if(this.removedParticleSystems != null)`
- **ctor** `if(this.particleSystems != null)`
- **ctor** `if(this.removedParticleSystems != null)`
- **ctor** `if(particleSystemsOffset < 0)`
- **ctor** `if(particleSystemsCount < 0)`
- **ctor** `if(particleSystemsCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(removedParticleSystemsOffset < 0)`
- **ctor** `if(removedParticleSystemsCount < 0)`
- **ctor** `if(removedParticleSystemsCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(this.particleSystems != null)`
- **ctor** `if(obj instanceof UpdateParticleSystems)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, dictPos)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ParticleSystems", particleSystemsCount)`
- **ctor** `negativeLength("key", keyLen)`
- **ctor** `negativeLength("RemovedParticleSystems", removedParticleSystemsCount)`
- **ctor** `negativeLength("removedParticleSystems[" + i + "]", strLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, dictPos)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, dictPos)`
- **ctor** `readVarString(buf, elemPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(particleSystemsOffsetSlot, -1)`
- **ctor** `setIntLE(removedParticleSystemsOffsetSlot, -1)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **ctor** `stringTooLong("removedParticleSystems[" + i + "]", strLen, 4096000)`
- **method** `public UpdateParticleSystems(@Nonnull UpdateType type, @Nullable Map<String, ParticleSystem> particleSystems, @Nullable String[] removedParticleSystems)`
- **method** `public UpdateParticleSystems(@Nonnull UpdateParticleSystems other)`
- **method** `new UpdateParticleSystems()`
- **method** `new UpdateParticleSystems()`
- **method** `public UpdateParticleSystems()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.removedParticleSystems.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, item, 4096000)`

