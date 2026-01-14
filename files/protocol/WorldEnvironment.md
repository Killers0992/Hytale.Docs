# protocol/WorldEnvironment.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/WorldEnvironment.java`

## Types

### class `WorldEnvironment`

```java
public class WorldEnvironment
```

#### Fields

- `int arrLen`
- `WorldEnvironment copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `FluidParticle> fluidParticles`
- `int fluidParticlesCount`
- `< fluidParticlesCount`
- `int fluidParticlesCount`
- `< fluidParticlesCount`
- `int fluidParticlesOffset`
- `int fluidParticlesOffsetSlot`
- `int fluidParticlesSize`
- `int i`
- `int i`
- `int i`
- `int i`
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `int key`
- `FluidParticle> m`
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
- `WorldEnvironment obj`
- `return obj`
- `WorldEnvironment other`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `int[] tagIndexes`  
  _public_
- `int tagIndexesCount`
- `< tagIndexesCount`
- `int tagIndexesCount`
- `int tagIndexesOffset`
- `int tagIndexesOffsetSlot`
- `return true`
- `FluidParticle val`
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
- `Color waterTint`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("TagIndexes", tagIndexesCount, 4096000)`
- **ctor** `arrayTooLong("TagIndexes", this.tagIndexes.length, 4096000)`
- **method** `WorldEnvironment clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `WorldEnvironment deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("FluidParticles", fluidParticlesCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 16 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for FluidParticles")`
- **ctor** `error("Offset out of bounds for FluidParticles")`
- **ctor** `error("Invalid dictionary count for FluidParticles")`
- **ctor** `error("FluidParticles exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Invalid offset for TagIndexes")`
- **ctor** `error("Offset out of bounds for TagIndexes")`
- **ctor** `error("Invalid array count for TagIndexes")`
- **ctor** `error("TagIndexes exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading TagIndexes")`
- **ctor** `for(int i = 0; i < fluidParticlesCount; i++)`
- **ctor** `for(int i = 0; i < tagIndexesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < fluidParticlesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(dictPos)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(varPos2 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.id)`
- **ctor** `hashCode(this.waterTint)`
- **ctor** `hashCode(this.fluidParticles)`
- **ctor** `hashCode(this.tagIndexes)`
- **ctor** `if(this.waterTint != null)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.tagIndexes != null)`
- **ctor** `if(this.fluidParticles != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(fluidParticlesOffset < 0)`
- **ctor** `if(fluidParticlesCount < 0)`
- **ctor** `if(fluidParticlesCount > 4096000)`
- **ctor** `if(tagIndexesOffset < 0)`
- **ctor** `if(tagIndexesCount < 0)`
- **ctor** `if(tagIndexesCount > 4096000)`
- **ctor** `if(this.fluidParticles != null)`
- **ctor** `if(obj instanceof WorldEnvironment)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("FluidParticles", fluidParticlesCount)`
- **ctor** `negativeLength("TagIndexes", tagIndexesCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(fluidParticlesOffsetSlot, -1)`
- **ctor** `setIntLE(tagIndexesOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **method** `public WorldEnvironment(@Nullable String id, @Nullable Color waterTint, @Nullable Map<Integer, FluidParticle> fluidParticles, @Nullable int[] tagIndexes)`
- **method** `public WorldEnvironment()`
- **method** `public WorldEnvironment(@Nonnull WorldEnvironment other)`
- **method** `new WorldEnvironment()`
- **method** `new WorldEnvironment()`
- **ctor** `write(buf, this.tagIndexes.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(item)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeZero(3)`

