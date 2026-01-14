# protocol/ParticleSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ParticleSystem.java`

## Types

### class `ParticleSystem`

```java
public class ParticleSystem
```

#### Fields

- `int arrLen`
- `< arrLen`
- `float boundingRadius`  
  _public_
- `ParticleSystem copy`
- `return copy`
- `float cullDistance`  
  _public_
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `boolean isImportant`  
  _public_
- `float lifeSpan`  
  _public_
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
- `ParticleSystem obj`
- `return obj`
- `ParticleSystem other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `ParticleSpawnerGroup[] spawners`  
  _public_
- `int spawnersCount`
- `< spawnersCount`
- `int spawnersCount`
- `< spawnersCount`
- `int spawnersOffset`
- `int spawnersOffsetSlot`
- `int spawnersSize`
- `int startPos`
- `ValidationResult structResult`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("Spawners", spawnersCount, 4096000)`
- **ctor** `arrayTooLong("Spawners", this.spawners.length, 4096000)`
- **method** `ParticleSystem clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `ParticleSystem deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 22 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Spawners")`
- **ctor** `error("Offset out of bounds for Spawners")`
- **ctor** `error("Invalid array count for Spawners")`
- **ctor** `error("Spawners exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < spawnersCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < spawnersCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getFloatLE(offset + 9)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.id)`
- **ctor** `hashCode(this.lifeSpan)`
- **ctor** `hashCode(this.cullDistance)`
- **ctor** `hashCode(this.boundingRadius)`
- **ctor** `hashCode(this.isImportant)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.spawners != null)`
- **ctor** `if(this.spawners != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(spawnersOffset < 0)`
- **ctor** `if(spawnersCount < 0)`
- **ctor** `if(spawnersCount > 4096000)`
- **ctor** `if(obj instanceof ParticleSystem)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Spawners", spawnersCount)`
- **method** `public ParticleSystem()`
- **method** `public ParticleSystem(@Nullable String id, @Nullable ParticleSpawnerGroup[] spawners, float lifeSpan, float cullDistance, float boundingRadius, boolean isImportant)`
- **method** `public ParticleSystem(@Nonnull ParticleSystem other)`
- **method** `new ParticleSystem()`
- **method** `new ParticleSystem()`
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
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(spawnersOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.spawners.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.isImportant ? 1 : 0)`
- **ctor** `writeFloatLE(this.lifeSpan)`
- **ctor** `writeFloatLE(this.cullDistance)`
- **ctor** `writeFloatLE(this.boundingRadius)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`

