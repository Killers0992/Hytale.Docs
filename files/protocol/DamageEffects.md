# protocol/DamageEffects.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/DamageEffects.java`

## Types

### class `DamageEffects`

```java
public class DamageEffects
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `DamageEffects copy`
- `return copy`
- `int elemPos`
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
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `ModelParticle[] modelParticles`  
  _public_
- `int modelParticlesCount`
- `< modelParticlesCount`
- `int modelParticlesCount`
- `< modelParticlesCount`
- `int modelParticlesOffset`
- `int modelParticlesOffsetSlot`
- `int modelParticlesSize`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `DamageEffects obj`
- `return obj`
- `DamageEffects other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `int soundEventIndex`  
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
- `WorldParticle[] worldParticles`  
  _public_
- `int worldParticlesCount`
- `< worldParticlesCount`
- `int worldParticlesCount`
- `< worldParticlesCount`
- `int worldParticlesOffset`
- `int worldParticlesOffsetSlot`
- `int worldParticlesSize`

#### Methods / Constructors

- **ctor** `arrayTooLong("ModelParticles", modelParticlesCount, 4096000)`
- **ctor** `arrayTooLong("WorldParticles", worldParticlesCount, 4096000)`
- **ctor** `arrayTooLong("ModelParticles", this.modelParticles.length, 4096000)`
- **ctor** `arrayTooLong("WorldParticles", this.worldParticles.length, 4096000)`
- **method** `DamageEffects clone()`  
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
- **method** `public DamageEffects()`
- **method** `public DamageEffects(@Nullable ModelParticle[] modelParticles, @Nullable WorldParticle[] worldParticles, int soundEventIndex)`
- **method** `public DamageEffects(@Nonnull DamageEffects other)`
- **method** `new DamageEffects()`
- **method** `new DamageEffects()`
- **method** `DamageEffects deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for ModelParticles")`
- **ctor** `error("Offset out of bounds for ModelParticles")`
- **ctor** `error("Invalid array count for ModelParticles")`
- **ctor** `error("ModelParticles exceeds max length 4096000")`
- **ctor** `error("Invalid offset for WorldParticles")`
- **ctor** `error("Offset out of bounds for WorldParticles")`
- **ctor** `error("Invalid array count for WorldParticles")`
- **ctor** `error("WorldParticles exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < modelParticlesCount; i++)`
- **ctor** `for(int i = 0; i < worldParticlesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < modelParticlesCount; i++)`
- **ctor** `for(int i = 0; i < worldParticlesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.soundEventIndex)`
- **ctor** `if(this.modelParticles != null)`
- **ctor** `if(this.worldParticles != null)`
- **ctor** `if(this.modelParticles != null)`
- **ctor** `if(this.worldParticles != null)`
- **ctor** `if(modelParticlesOffset < 0)`
- **ctor** `if(modelParticlesCount < 0)`
- **ctor** `if(modelParticlesCount > 4096000)`
- **ctor** `if(worldParticlesOffset < 0)`
- **ctor** `if(worldParticlesCount < 0)`
- **ctor** `if(worldParticlesCount > 4096000)`
- **ctor** `if(obj instanceof DamageEffects)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ModelParticles", modelParticlesCount)`
- **ctor** `negativeLength("WorldParticles", worldParticlesCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(modelParticlesOffsetSlot, -1)`
- **ctor** `setIntLE(worldParticlesOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.modelParticles.length)`
- **ctor** `write(buf, this.worldParticles.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.soundEventIndex)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

