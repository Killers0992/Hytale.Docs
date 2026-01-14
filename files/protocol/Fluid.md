# protocol/Fluid.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Fluid.java`

## Types

### class `Fluid`

```java
public class Fluid
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int arrLen`
- `int arrLen`
- `String blockParticleSetId`  
  _public_
- `int blockParticleSetIdLen`
- `int blockParticleSetIdLen`
- `int blockParticleSetIdOffset`
- `int blockParticleSetIdOffsetSlot`
- `int blockSoundSetIndex`  
  _public_
- `Fluid copy`
- `return copy`
- `BlockTextures[] cubeTextures`  
  _public_
- `int cubeTexturesCount`
- `< cubeTexturesCount`
- `int cubeTexturesCount`
- `< cubeTexturesCount`
- `int cubeTexturesOffset`
- `int cubeTexturesOffsetSlot`
- `int cubeTexturesSize`
- `int elemPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int fluidFXIndex`  
  _public_
- `int i`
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
- `ColorLight light`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int maxFluidLevel`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `Fluid obj`
- `return obj`
- `Opacity opacity`  
  _public_
- `Fluid other`
- `Color particleColor`  
  _public_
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
- `boolean requiresAlphaBlending`  
  _public_
- `int result`
- `return result`
- `ShaderType[] shaderEffect`  
  _public_
- `int shaderEffectCount`
- `< shaderEffectCount`
- `int shaderEffectCount`
- `int shaderEffectOffset`
- `int shaderEffectOffsetSlot`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `ValidationResult structResult`
- `int[] tagIndexes`  
  _public_
- `int tagIndexesCount`
- `< tagIndexesCount`
- `int tagIndexesCount`
- `int tagIndexesOffset`
- `int tagIndexesOffsetSlot`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`
- `int varPos4`

#### Methods / Constructors

- **ctor** `arrayTooLong("CubeTextures", cubeTexturesCount, 4096000)`
- **ctor** `arrayTooLong("ShaderEffect", shaderEffectCount, 4096000)`
- **ctor** `arrayTooLong("TagIndexes", tagIndexesCount, 4096000)`
- **ctor** `arrayTooLong("CubeTextures", this.cubeTextures.length, 4096000)`
- **ctor** `arrayTooLong("ShaderEffect", this.shaderEffect.length, 4096000)`
- **ctor** `arrayTooLong("TagIndexes", this.tagIndexes.length, 4096000)`
- **method** `Fluid clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `Fluid deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 7)`
- **ctor** `deserialize(buf, offset + 19)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 42 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for CubeTextures")`
- **ctor** `error("Offset out of bounds for CubeTextures")`
- **ctor** `error("Invalid array count for CubeTextures")`
- **ctor** `error("CubeTextures exceeds max length 4096000")`
- **ctor** `error("Invalid offset for ShaderEffect")`
- **ctor** `error("Offset out of bounds for ShaderEffect")`
- **ctor** `error("Invalid array count for ShaderEffect")`
- **ctor** `error("ShaderEffect exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ShaderEffect")`
- **ctor** `error("Invalid offset for BlockParticleSetId")`
- **ctor** `error("Offset out of bounds for BlockParticleSetId")`
- **ctor** `error("Invalid string length for BlockParticleSetId")`
- **ctor** `error("BlockParticleSetId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading BlockParticleSetId")`
- **ctor** `error("Invalid offset for TagIndexes")`
- **ctor** `error("Offset out of bounds for TagIndexes")`
- **ctor** `error("Invalid array count for TagIndexes")`
- **ctor** `error("TagIndexes exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading TagIndexes")`
- **method** `public Fluid(@Nullable String id, int maxFluidLevel, @Nullable BlockTextures[] cubeTextures, boolean requiresAlphaBlending, @Nonnull Opacity opacity, @Nullable ShaderType[] shaderEffect, @Nullable ColorLight light, int fluidFXIndex, int blockSoundSetIndex, @Nullable String blockParticleSetId, @Nullable Color particleColor, @Nullable int[] tagIndexes)`
- **method** `public Fluid(@Nonnull Fluid other)`
- **method** `new Fluid()`
- **method** `new Fluid()`
- **method** `public Fluid()`
- **ctor** `for(int i = 0; i < cubeTexturesCount; i++)`
- **ctor** `for(int i = 0; i < shaderEffectCount; i++)`
- **ctor** `for(int i = 0; i < tagIndexesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < cubeTexturesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 30)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `getIntLE(varPos4 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 30)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 30)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.id)`
- **ctor** `hashCode(this.maxFluidLevel)`
- **ctor** `hashCode(this.requiresAlphaBlending)`
- **ctor** `hashCode(this.opacity)`
- **ctor** `hashCode(this.light)`
- **ctor** `hashCode(this.fluidFXIndex)`
- **ctor** `hashCode(this.blockSoundSetIndex)`
- **ctor** `hashCode(this.blockParticleSetId)`
- **ctor** `hashCode(this.particleColor)`
- **ctor** `hashCode(this.tagIndexes)`
- **ctor** `if(this.light != null)`
- **ctor** `if(this.particleColor != null)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.cubeTextures != null)`
- **ctor** `if(this.shaderEffect != null)`
- **ctor** `if(this.blockParticleSetId != null)`
- **ctor** `if(this.tagIndexes != null)`
- **ctor** `if(this.cubeTextures != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(cubeTexturesOffset < 0)`
- **ctor** `if(cubeTexturesCount < 0)`
- **ctor** `if(cubeTexturesCount > 4096000)`
- **ctor** `if(shaderEffectOffset < 0)`
- **ctor** `if(shaderEffectCount < 0)`
- **ctor** `if(shaderEffectCount > 4096000)`
- **ctor** `if(blockParticleSetIdOffset < 0)`
- **ctor** `if(blockParticleSetIdLen < 0)`
- **ctor** `if(blockParticleSetIdLen > 4096000)`
- **ctor** `if(tagIndexesOffset < 0)`
- **ctor** `if(tagIndexesCount < 0)`
- **ctor** `if(tagIndexesCount > 4096000)`
- **ctor** `if(obj instanceof Fluid)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, varPos4)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("CubeTextures", cubeTexturesCount)`
- **ctor** `negativeLength("ShaderEffect", shaderEffectCount)`
- **ctor** `negativeLength("BlockParticleSetId", blockParticleSetIdLen)`
- **ctor** `negativeLength("TagIndexes", tagIndexesCount)`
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
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos3, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(cubeTexturesOffsetSlot, -1)`
- **ctor** `setIntLE(shaderEffectOffsetSlot, -1)`
- **ctor** `setIntLE(blockParticleSetIdOffsetSlot, -1)`
- **ctor** `setIntLE(tagIndexesOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringSize(this.blockParticleSetId)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **ctor** `stringTooLong("BlockParticleSetId", blockParticleSetIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.cubeTextures.length)`
- **ctor** `write(buf, this.shaderEffect.length)`
- **ctor** `write(buf, this.tagIndexes.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.requiresAlphaBlending ? 1 : 0)`
- **ctor** `writeIntLE(this.maxFluidLevel)`
- **ctor** `writeIntLE(this.fluidFXIndex)`
- **ctor** `writeIntLE(this.blockSoundSetIndex)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(item)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeVarString(buf, this.blockParticleSetId, 4096000)`
- **ctor** `writeZero(4)`
- **ctor** `writeZero(3)`

