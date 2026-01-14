# protocol/ReverbEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ReverbEffect.java`

## Types

### class `ReverbEffect`

```java
public class ReverbEffect
```

#### Fields

- `float airAbsorptionHighFrequencyGain`  
  _public_
- `ReverbEffect copy`
- `return copy`
- `float decayTime`  
  _public_
- `float diffusion`  
  _public_
- `float dryGain`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float gain`  
  _public_
- `float highFrequencyDecayRatio`  
  _public_
- `float highFrequencyGain`  
  _public_
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idVarLen`
- `float lateReverbDelay`  
  _public_
- `float lateReverbGain`  
  _public_
- `boolean limitDecayHighFrequency`  
  _public_
- `int MAX_SIZE`  
  _final_
- `float modalDensity`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ReverbEffect obj`
- `return obj`
- `ReverbEffect other`
- `int pos`
- `int pos`
- `int pos`
- `float reflectionDelay`  
  _public_
- `float reflectionGain`  
  _public_
- `float roomRolloffFactor`  
  _public_
- `int size`
- `return size`
- `int sl`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ReverbEffect clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ReverbEffect deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 54 bytes")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getFloatLE(offset + 9)`
- **ctor** `getFloatLE(offset + 13)`
- **ctor** `getFloatLE(offset + 17)`
- **ctor** `getFloatLE(offset + 21)`
- **ctor** `getFloatLE(offset + 25)`
- **ctor** `getFloatLE(offset + 29)`
- **ctor** `getFloatLE(offset + 33)`
- **ctor** `getFloatLE(offset + 37)`
- **ctor** `getFloatLE(offset + 41)`
- **ctor** `getFloatLE(offset + 45)`
- **ctor** `getFloatLE(offset + 49)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(obj instanceof ReverbEffect)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `public ReverbEffect()`
- **method** `public ReverbEffect(@Nullable String id, float dryGain, float modalDensity, float diffusion, float gain, float highFrequencyGain, float decayTime, float highFrequencyDecayRatio, float reflectionGain, float reflectionDelay, float lateReverbGain, float lateReverbDelay, float roomRolloffFactor, float airAbsorptionHighFrequencyGain, boolean limitDecayHighFrequency)`
- **method** `public ReverbEffect(@Nonnull ReverbEffect other)`
- **method** `new ReverbEffect()`
- **method** `new ReverbEffect()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.limitDecayHighFrequency ? 1 : 0)`
- **ctor** `writeFloatLE(this.dryGain)`
- **ctor** `writeFloatLE(this.modalDensity)`
- **ctor** `writeFloatLE(this.diffusion)`
- **ctor** `writeFloatLE(this.gain)`
- **ctor** `writeFloatLE(this.highFrequencyGain)`
- **ctor** `writeFloatLE(this.decayTime)`
- **ctor** `writeFloatLE(this.highFrequencyDecayRatio)`
- **ctor** `writeFloatLE(this.reflectionGain)`
- **ctor** `writeFloatLE(this.reflectionDelay)`
- **ctor** `writeFloatLE(this.lateReverbGain)`
- **ctor** `writeFloatLE(this.lateReverbDelay)`
- **ctor** `writeFloatLE(this.roomRolloffFactor)`
- **ctor** `writeFloatLE(this.airAbsorptionHighFrequencyGain)`
- **ctor** `writeVarString(buf, this.id, 4096000)`

