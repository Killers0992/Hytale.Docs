# protocol/AmbienceFXSoundEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AmbienceFXSoundEffect.java`

## Types

### class `AmbienceFXSoundEffect`

```java
public class AmbienceFXSoundEffect
```

#### Fields

- `AmbienceFXSoundEffect copy`
- `return copy`
- `int equalizerEffectIndex`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean isInstant`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `AmbienceFXSoundEffect obj`
- `return obj`
- `AmbienceFXSoundEffect other`
- `int reverbEffectIndex`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AmbienceFXSoundEffect()`
- **method** `public AmbienceFXSoundEffect(int reverbEffectIndex, int equalizerEffectIndex, boolean isInstant)`
- **method** `public AmbienceFXSoundEffect(@Nonnull AmbienceFXSoundEffect other)`
- **method** `new AmbienceFXSoundEffect()`
- **method** `new AmbienceFXSoundEffect()`
- **method** `AmbienceFXSoundEffect clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AmbienceFXSoundEffect deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof AmbienceFXSoundEffect)`
- **ctor** `return(this.reverbEffectIndex == other.reverbEffectIndex && this.equalizerEffectIndex == other.equalizerEffectIndex && this.isInstant == other.isInstant)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.isInstant ? 1 : 0)`
- **ctor** `writeIntLE(this.reverbEffectIndex)`
- **ctor** `writeIntLE(this.equalizerEffectIndex)`

