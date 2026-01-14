# protocol/AmbienceFXConditions.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AmbienceFXConditions.java`

## Types

### class `AmbienceFXConditions`

```java
public class AmbienceFXConditions
```

#### Fields

- `Range altitude`  
  _public_
- `int arrLen`
- `int arrLen`
- `int arrLen`
- `int arrLen`
- `< arrLen`
- `AmbienceFXConditions copy`
- `return copy`
- `Rangef dayTime`  
  _public_
- `int elemPos`
- `int[] environmentIndices`  
  _public_
- `int environmentIndicesCount`
- `< environmentIndicesCount`
- `int environmentIndicesCount`
- `int environmentIndicesOffset`
- `int environmentIndicesOffsetSlot`
- `int environmentTagPatternIndex`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean floor`  
  _public_
- `int[] fluidFXIndices`  
  _public_
- `int fluidFXIndicesCount`
- `< fluidFXIndicesCount`
- `int fluidFXIndicesCount`
- `int fluidFXIndicesOffset`
- `int fluidFXIndicesOffsetSlot`
- `Rangeb globalLightLevel`  
  _public_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `boolean never`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `AmbienceFXConditions obj`
- `return obj`
- `AmbienceFXConditions other`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `int result`
- `return result`
- `boolean roof`  
  _public_
- `int roofMaterialTagPatternIndex`  
  _public_
- `int size`
- `return size`
- `int startPos`
- `Rangeb sunLightLevel`  
  _public_
- `AmbienceFXBlockSoundSet[] surroundingBlockSoundSets`  
  _public_
- `int surroundingBlockSoundSetsCount`
- `< surroundingBlockSoundSetsCount`
- `int surroundingBlockSoundSetsCount`
- `int surroundingBlockSoundSetsOffset`
- `int surroundingBlockSoundSetsOffsetSlot`
- `Rangeb torchLightLevel`  
  _public_
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`
- `Rangeb walls`  
  _public_
- `int[] weatherIndices`  
  _public_
- `int weatherIndicesCount`
- `< weatherIndicesCount`
- `int weatherIndicesCount`
- `int weatherIndicesOffset`
- `int weatherIndicesOffsetSlot`
- `int weatherTagPatternIndex`  
  _public_

#### Methods / Constructors

- **method** `public AmbienceFXConditions(boolean never, @Nullable int[] environmentIndices, @Nullable int[] weatherIndices, @Nullable int[] fluidFXIndices, int environmentTagPatternIndex, int weatherTagPatternIndex, @Nullable AmbienceFXBlockSoundSet[] surroundingBlockSoundSets, @Nullable Range altitude, @Nullable Rangeb walls, boolean roof, int roofMaterialTagPatternIndex, boolean floor, @Nullable Rangeb sunLightLevel, @Nullable Rangeb torchLightLevel, @Nullable Rangeb globalLightLevel, @Nullable Rangef dayTime)`
- **method** `public AmbienceFXConditions()`
- **method** `public AmbienceFXConditions(@Nonnull AmbienceFXConditions other)`
- **method** `new AmbienceFXConditions()`
- **method** `new AmbienceFXConditions()`
- **ctor** `arrayTooLong("EnvironmentIndices", environmentIndicesCount, 4096000)`
- **ctor** `arrayTooLong("WeatherIndices", weatherIndicesCount, 4096000)`
- **ctor** `arrayTooLong("FluidFXIndices", fluidFXIndicesCount, 4096000)`
- **ctor** `arrayTooLong("SurroundingBlockSoundSets", surroundingBlockSoundSetsCount, 4096000)`
- **ctor** `arrayTooLong("EnvironmentIndices", this.environmentIndices.length, 4096000)`
- **ctor** `arrayTooLong("WeatherIndices", this.weatherIndices.length, 4096000)`
- **ctor** `arrayTooLong("FluidFXIndices", this.fluidFXIndices.length, 4096000)`
- **ctor** `arrayTooLong("SurroundingBlockSoundSets", this.surroundingBlockSoundSets.length, 4096000)`
- **method** `AmbienceFXConditions clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos3)`
- **method** `int computeSize()`  
  _public_
- **method** `AmbienceFXConditions deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 11)`
- **ctor** `deserialize(buf, offset + 19)`
- **ctor** `deserialize(buf, offset + 27)`
- **ctor** `deserialize(buf, offset + 29)`
- **ctor** `deserialize(buf, offset + 31)`
- **ctor** `deserialize(buf, offset + 33)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 57 bytes")`
- **ctor** `error("Invalid offset for EnvironmentIndices")`
- **ctor** `error("Offset out of bounds for EnvironmentIndices")`
- **ctor** `error("Invalid array count for EnvironmentIndices")`
- **ctor** `error("EnvironmentIndices exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading EnvironmentIndices")`
- **ctor** `error("Invalid offset for WeatherIndices")`
- **ctor** `error("Offset out of bounds for WeatherIndices")`
- **ctor** `error("Invalid array count for WeatherIndices")`
- **ctor** `error("WeatherIndices exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading WeatherIndices")`
- **ctor** `error("Invalid offset for FluidFXIndices")`
- **ctor** `error("Offset out of bounds for FluidFXIndices")`
- **ctor** `error("Invalid array count for FluidFXIndices")`
- **ctor** `error("FluidFXIndices exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading FluidFXIndices")`
- **ctor** `error("Invalid offset for SurroundingBlockSoundSets")`
- **ctor** `error("Offset out of bounds for SurroundingBlockSoundSets")`
- **ctor** `error("Invalid array count for SurroundingBlockSoundSets")`
- **ctor** `error("SurroundingBlockSoundSets exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading SurroundingBlockSoundSets")`
- **ctor** `for(int i = 0; i < environmentIndicesCount; i++)`
- **ctor** `for(int i = 0; i < weatherIndicesCount; i++)`
- **ctor** `for(int i = 0; i < fluidFXIndicesCount; i++)`
- **ctor** `for(int i = 0; i < surroundingBlockSoundSetsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `getIntLE(offset + 3)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(varPos0 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(varPos1 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 49)`
- **ctor** `getIntLE(varPos2 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 53)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(offset + 49)`
- **ctor** `getIntLE(offset + 53)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(offset + 49)`
- **ctor** `getIntLE(offset + 53)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.never)`
- **ctor** `hashCode(this.environmentIndices)`
- **ctor** `hashCode(this.weatherIndices)`
- **ctor** `hashCode(this.fluidFXIndices)`
- **ctor** `hashCode(this.environmentTagPatternIndex)`
- **ctor** `hashCode(this.weatherTagPatternIndex)`
- **ctor** `hashCode(this.altitude)`
- **ctor** `hashCode(this.walls)`
- **ctor** `hashCode(this.roof)`
- **ctor** `hashCode(this.roofMaterialTagPatternIndex)`
- **ctor** `hashCode(this.floor)`
- **ctor** `hashCode(this.sunLightLevel)`
- **ctor** `hashCode(this.torchLightLevel)`
- **ctor** `hashCode(this.globalLightLevel)`
- **ctor** `hashCode(this.dayTime)`
- **ctor** `if(this.altitude != null)`
- **ctor** `if(this.walls != null)`
- **ctor** `if(this.sunLightLevel != null)`
- **ctor** `if(this.torchLightLevel != null)`
- **ctor** `if(this.globalLightLevel != null)`
- **ctor** `if(this.dayTime != null)`
- **ctor** `if(this.environmentIndices != null)`
- **ctor** `if(this.weatherIndices != null)`
- **ctor** `if(this.fluidFXIndices != null)`
- **ctor** `if(this.surroundingBlockSoundSets != null)`
- **ctor** `if(environmentIndicesOffset < 0)`
- **ctor** `if(environmentIndicesCount < 0)`
- **ctor** `if(environmentIndicesCount > 4096000)`
- **ctor** `if(weatherIndicesOffset < 0)`
- **ctor** `if(weatherIndicesCount < 0)`
- **ctor** `if(weatherIndicesCount > 4096000)`
- **ctor** `if(fluidFXIndicesOffset < 0)`
- **ctor** `if(fluidFXIndicesCount < 0)`
- **ctor** `if(fluidFXIndicesCount > 4096000)`
- **ctor** `if(surroundingBlockSoundSetsOffset < 0)`
- **ctor** `if(surroundingBlockSoundSetsCount < 0)`
- **ctor** `if(surroundingBlockSoundSetsCount > 4096000)`
- **ctor** `if(obj instanceof AmbienceFXConditions)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buf, pos3)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("EnvironmentIndices", environmentIndicesCount)`
- **ctor** `negativeLength("WeatherIndices", weatherIndicesCount)`
- **ctor** `negativeLength("FluidFXIndices", fluidFXIndicesCount)`
- **ctor** `negativeLength("SurroundingBlockSoundSets", surroundingBlockSoundSetsCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readBytes(buf, offset, 2)`
- **ctor** `readBytes(buf, offset, 2)`
- **ctor** `readBytes(buffer, offset, 2)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(environmentIndicesOffsetSlot, -1)`
- **ctor** `setIntLE(weatherIndicesOffsetSlot, -1)`
- **ctor** `setIntLE(fluidFXIndicesOffsetSlot, -1)`
- **ctor** `setIntLE(surroundingBlockSoundSetsOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.environmentIndices.length)`
- **ctor** `write(buf, this.weatherIndices.length)`
- **ctor** `write(buf, this.fluidFXIndices.length)`
- **ctor** `write(buf, this.surroundingBlockSoundSets.length)`
- **ctor** `writeByte(this.never ? 1 : 0)`
- **ctor** `writeByte(this.roof ? 1 : 0)`
- **ctor** `writeByte(this.floor ? 1 : 0)`
- **ctor** `writeBytes(nullBits)`
- **ctor** `writeIntLE(this.environmentTagPatternIndex)`
- **ctor** `writeIntLE(this.weatherTagPatternIndex)`
- **ctor** `writeIntLE(this.roofMaterialTagPatternIndex)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(item)`
- **ctor** `writeIntLE(item)`
- **ctor** `writeIntLE(item)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(2)`
- **ctor** `writeZero(2)`
- **ctor** `writeZero(2)`
- **ctor** `writeZero(2)`
- **ctor** `writeZero(8)`

