# protocol/SoundEventLayerRandomSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/SoundEventLayerRandomSettings.java`

## Types

### class `SoundEventLayerRandomSettings`

```java
public class SoundEventLayerRandomSettings
```

#### Fields

- `SoundEventLayerRandomSettings copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `float maxPitch`  
  _public_
- `float maxStartOffset`  
  _public_
- `float maxVolume`  
  _public_
- `float minPitch`  
  _public_
- `float minVolume`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SoundEventLayerRandomSettings obj`
- `return obj`
- `SoundEventLayerRandomSettings other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SoundEventLayerRandomSettings clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SoundEventLayerRandomSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 20 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 12)`
- **ctor** `getFloatLE(offset + 16)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SoundEventLayerRandomSettings)`
- **ctor** `return(this.minVolume == other.minVolume && this.maxVolume == other.maxVolume && this.minPitch == other.minPitch && this.maxPitch == other.maxPitch && this.maxStartOffset == other.maxStartOffset)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SoundEventLayerRandomSettings()`
- **method** `public SoundEventLayerRandomSettings(float minVolume, float maxVolume, float minPitch, float maxPitch, float maxStartOffset)`
- **method** `public SoundEventLayerRandomSettings(@Nonnull SoundEventLayerRandomSettings other)`
- **method** `new SoundEventLayerRandomSettings()`
- **method** `new SoundEventLayerRandomSettings()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.minVolume)`
- **ctor** `writeFloatLE(this.maxVolume)`
- **ctor** `writeFloatLE(this.minPitch)`
- **ctor** `writeFloatLE(this.maxPitch)`
- **ctor** `writeFloatLE(this.maxStartOffset)`

