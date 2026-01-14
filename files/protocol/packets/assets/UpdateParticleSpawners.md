# protocol/packets/assets/UpdateParticleSpawners.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateParticleSpawners.java`

## Types

### class `UpdateParticleSpawners`

```java
public class UpdateParticleSpawners implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `UpdateParticleSpawners copy`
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
- `ParticleSpawner> m`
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
- `UpdateParticleSpawners obj`
- `return obj`
- `UpdateParticleSpawners other`
- `int PACKET_ID`  
  _final_
- `ParticleSpawner> particleSpawners`
- `int particleSpawnersCount`
- `< particleSpawnersCount`
- `int particleSpawnersCount`
- `< particleSpawnersCount`
- `int particleSpawnersOffset`
- `int particleSpawnersOffsetSlot`
- `int particleSpawnersSize`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `String[] removedParticleSpawners`  
  _public_
- `int removedParticleSpawnersCount`
- `< removedParticleSpawnersCount`
- `int removedParticleSpawnersCount`
- `< removedParticleSpawnersCount`
- `int removedParticleSpawnersOffset`
- `int removedParticleSpawnersOffsetSlot`
- `int removedParticleSpawnersSize`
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
- `ParticleSpawner val`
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

- **ctor** `arrayTooLong("RemovedParticleSpawners", removedParticleSpawnersCount, 4096000)`
- **ctor** `arrayTooLong("RemovedParticleSpawners", this.removedParticleSpawners.length, 4096000)`
- **method** `UpdateParticleSpawners clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateParticleSpawners deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("ParticleSpawners", particleSpawnersCount, 4096000)`
- **ctor** `duplicateKey("particleSpawners", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 10 bytes")`
- **ctor** `error("Invalid offset for ParticleSpawners")`
- **ctor** `error("Offset out of bounds for ParticleSpawners")`
- **ctor** `error("Invalid dictionary count for ParticleSpawners")`
- **ctor** `error("ParticleSpawners exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Invalid offset for RemovedParticleSpawners")`
- **ctor** `error("Offset out of bounds for RemovedParticleSpawners")`
- **ctor** `error("Invalid array count for RemovedParticleSpawners")`
- **ctor** `error("RemovedParticleSpawners exceeds max length 4096000")`
- **ctor** `error("Invalid string length in RemovedParticleSpawners")`
- **ctor** `error("Buffer overflow reading string in RemovedParticleSpawners")`
- **ctor** `for(int i = 0; i < particleSpawnersCount; i++)`
- **ctor** `for(int i = 0; i < removedParticleSpawnersCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < particleSpawnersCount; i++)`
- **ctor** `for(int i = 0; i < removedParticleSpawnersCount; i++)`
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
- **ctor** `hashCode(this.particleSpawners)`
- **ctor** `if(this.removedParticleSpawners != null)`
- **ctor** `if(this.particleSpawners != null)`
- **ctor** `if(this.removedParticleSpawners != null)`
- **ctor** `if(particleSpawnersOffset < 0)`
- **ctor** `if(particleSpawnersCount < 0)`
- **ctor** `if(particleSpawnersCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(removedParticleSpawnersOffset < 0)`
- **ctor** `if(removedParticleSpawnersCount < 0)`
- **ctor** `if(removedParticleSpawnersCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(this.particleSpawners != null)`
- **ctor** `if(obj instanceof UpdateParticleSpawners)`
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
- **ctor** `negativeLength("ParticleSpawners", particleSpawnersCount)`
- **ctor** `negativeLength("key", keyLen)`
- **ctor** `negativeLength("RemovedParticleSpawners", removedParticleSpawnersCount)`
- **ctor** `negativeLength("removedParticleSpawners[" + i + "]", strLen)`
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
- **ctor** `setIntLE(particleSpawnersOffsetSlot, -1)`
- **ctor** `setIntLE(removedParticleSpawnersOffsetSlot, -1)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **ctor** `stringTooLong("removedParticleSpawners[" + i + "]", strLen, 4096000)`
- **method** `public UpdateParticleSpawners(@Nonnull UpdateType type, @Nullable Map<String, ParticleSpawner> particleSpawners, @Nullable String[] removedParticleSpawners)`
- **method** `public UpdateParticleSpawners(@Nonnull UpdateParticleSpawners other)`
- **method** `new UpdateParticleSpawners()`
- **method** `new UpdateParticleSpawners()`
- **method** `public UpdateParticleSpawners()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.removedParticleSpawners.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, item, 4096000)`

