# protocol/BlockParticleSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BlockParticleSet.java`

## Types

### class `BlockParticleSet`

```java
public class BlockParticleSet
```

#### Fields

- `Color color`  
  _public_
- `BlockParticleSet copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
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
- `BlockParticleEvent key`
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
- `BlockParticleSet obj`
- `return obj`
- `BlockParticleSet other`
- `String> particleSystemIds`
- `int particleSystemIdsCount`
- `< particleSystemIdsCount`
- `int particleSystemIdsCount`
- `< particleSystemIdsCount`
- `int particleSystemIdsOffset`
- `int particleSystemIdsOffsetSlot`
- `int particleSystemIdsSize`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `Vector3f positionOffset`  
  _public_
- `Direction rotationOffset`  
  _public_
- `float scale`  
  _public_
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `return true`
- `String val`
- `int valLen`
- `int valueLen`
- `int valVarLen`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `public BlockParticleSet(@Nullable String id, @Nullable Color color, float scale, @Nullable Vector3f positionOffset, @Nullable Direction rotationOffset, @Nullable Map<BlockParticleEvent, String> particleSystemIds)`
- **method** `public BlockParticleSet()`
- **method** `public BlockParticleSet(@Nonnull BlockParticleSet other)`
- **method** `new BlockParticleSet()`
- **method** `new BlockParticleSet()`
- **method** `BlockParticleSet clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BlockParticleSet deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 8)`
- **ctor** `deserialize(buf, offset + 20)`
- **ctor** `dictionaryTooLarge("ParticleSystemIds", particleSystemIdsCount, 4096000)`
- **ctor** `duplicateKey("particleSystemIds", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 40 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for ParticleSystemIds")`
- **ctor** `error("Offset out of bounds for ParticleSystemIds")`
- **ctor** `error("Invalid dictionary count for ParticleSystemIds")`
- **ctor** `error("ParticleSystemIds exceeds max length 4096000")`
- **ctor** `error("Invalid string length for value")`
- **ctor** `error("value exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `for(int i = 0; i < particleSystemIdsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < particleSystemIdsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getIntLE(offset + 32)`
- **ctor** `getIntLE(offset + 36)`
- **ctor** `getIntLE(offset + 32)`
- **ctor** `getIntLE(offset + 36)`
- **ctor** `getIntLE(offset + 32)`
- **ctor** `getIntLE(offset + 36)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.color != null)`
- **ctor** `if(this.positionOffset != null)`
- **ctor** `if(this.rotationOffset != null)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.particleSystemIds != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(particleSystemIdsOffset < 0)`
- **ctor** `if(particleSystemIdsCount < 0)`
- **ctor** `if(particleSystemIdsCount > 4096000)`
- **ctor** `if(valueLen < 0)`
- **ctor** `if(valueLen > 4096000)`
- **ctor** `if(obj instanceof BlockParticleSet)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, dictPos)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("ParticleSystemIds", particleSystemIdsCount)`
- **ctor** `negativeLength("val", valLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, dictPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, ++pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, dictPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(particleSystemIdsOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **ctor** `stringTooLong("val", valLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.scale)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeZero(3)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

