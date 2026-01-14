# protocol/FluidFX.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/FluidFX.java`

## Types

### class `FluidFX`

```java
public class FluidFX
```

#### Fields

- `Color colorFilter`  
  _public_
- `float colorSaturation`  
  _public_
- `FluidFX copy`
- `return copy`
- `float distortionAmplitude`  
  _public_
- `float distortionFrequency`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `Color fogColor`  
  _public_
- `float fogDepthFalloff`  
  _public_
- `float fogDepthStart`  
  _public_
- `NearFar fogDistance`  
  _public_
- `FluidFog fogMode`  
  _public_
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `FluidFXMovementSettings movementSettings`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `FluidFX obj`
- `return obj`
- `FluidFX other`
- `FluidParticle particle`  
  _public_
- `int particleOffset`
- `int particleOffsetSlot`
- `ValidationResult particleResult`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `ShaderType shader`  
  _public_
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `FluidFX clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `FluidFX deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 3)`
- **ctor** `deserialize(buf, offset + 6)`
- **ctor** `deserialize(buf, offset + 22)`
- **ctor** `deserialize(buf, offset + 37)`
- **ctor** `deserialize(buf, varPos1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 69 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Particle")`
- **ctor** `error("Offset out of bounds for Particle")`
- **method** `public FluidFX(@Nullable String id, @Nonnull ShaderType shader, @Nonnull FluidFog fogMode, @Nullable Color fogColor, @Nullable NearFar fogDistance, float fogDepthStart, float fogDepthFalloff, @Nullable Color colorFilter, float colorSaturation, float distortionAmplitude, float distortionFrequency, @Nullable FluidParticle particle, @Nullable FluidFXMovementSettings movementSettings)`
- **method** `public FluidFX(@Nonnull FluidFX other)`
- **method** `new FluidFX()`
- **method** `new FluidFX()`
- **method** `public FluidFX()`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 14)`
- **ctor** `getFloatLE(offset + 18)`
- **ctor** `getFloatLE(offset + 25)`
- **ctor** `getFloatLE(offset + 29)`
- **ctor** `getFloatLE(offset + 33)`
- **ctor** `getIntLE(offset + 61)`
- **ctor** `getIntLE(offset + 65)`
- **ctor** `getIntLE(offset + 61)`
- **ctor** `getIntLE(offset + 65)`
- **ctor** `getIntLE(offset + 61)`
- **ctor** `getIntLE(offset + 65)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.fogColor != null)`
- **ctor** `if(this.fogDistance != null)`
- **ctor** `if(this.colorFilter != null)`
- **ctor** `if(this.movementSettings != null)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.particle != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(particleOffset < 0)`
- **ctor** `if(obj instanceof FluidFX)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(particleOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.fogDepthStart)`
- **ctor** `writeFloatLE(this.fogDepthFalloff)`
- **ctor** `writeFloatLE(this.colorSaturation)`
- **ctor** `writeFloatLE(this.distortionAmplitude)`
- **ctor** `writeFloatLE(this.distortionFrequency)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeZero(3)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(3)`
- **ctor** `writeZero(24)`

