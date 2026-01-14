# protocol/EqualizerEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/EqualizerEffect.java`

## Types

### class `EqualizerEffect`

```java
public class EqualizerEffect
```

#### Fields

- `EqualizerEffect copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float highCutOff`  
  _public_
- `float highGain`  
  _public_
- `float highMidCenter`  
  _public_
- `float highMidGain`  
  _public_
- `float highMidWidth`  
  _public_
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idVarLen`
- `float lowCutOff`  
  _public_
- `float lowGain`  
  _public_
- `float lowMidCenter`  
  _public_
- `float lowMidGain`  
  _public_
- `float lowMidWidth`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `EqualizerEffect obj`
- `return obj`
- `EqualizerEffect other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `EqualizerEffect clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `EqualizerEffect deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `public EqualizerEffect()`
- **method** `public EqualizerEffect(@Nullable String id, float lowGain, float lowCutOff, float lowMidGain, float lowMidCenter, float lowMidWidth, float highMidGain, float highMidCenter, float highMidWidth, float highGain, float highCutOff)`
- **method** `public EqualizerEffect(@Nonnull EqualizerEffect other)`
- **method** `new EqualizerEffect()`
- **method** `new EqualizerEffect()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 41 bytes")`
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
- **method** `int hashCode()`  
  _public_
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(obj instanceof EqualizerEffect)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.lowGain)`
- **ctor** `writeFloatLE(this.lowCutOff)`
- **ctor** `writeFloatLE(this.lowMidGain)`
- **ctor** `writeFloatLE(this.lowMidCenter)`
- **ctor** `writeFloatLE(this.lowMidWidth)`
- **ctor** `writeFloatLE(this.highMidGain)`
- **ctor** `writeFloatLE(this.highMidCenter)`
- **ctor** `writeFloatLE(this.highMidWidth)`
- **ctor** `writeFloatLE(this.highGain)`
- **ctor** `writeFloatLE(this.highCutOff)`
- **ctor** `writeVarString(buf, this.id, 4096000)`

