# protocol/AmbienceFXSound.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AmbienceFXSound.java`

## Types

### class `AmbienceFXSound`

```java
public class AmbienceFXSound
```

#### Fields

- `AmbienceFXAltitude altitude`  
  _public_
- `int blockSoundSetIndex`  
  _public_
- `AmbienceFXSound copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `Rangef frequency`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `AmbienceFXSound obj`
- `return obj`
- `AmbienceFXSound other`
- `AmbienceFXSoundPlay3D play3D`  
  _public_
- `Range radius`  
  _public_
- `int soundEventIndex`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AmbienceFXSound(int soundEventIndex, @Nonnull AmbienceFXSoundPlay3D play3D, int blockSoundSetIndex, @Nonnull AmbienceFXAltitude altitude, @Nullable Rangef frequency, @Nullable Range radius)`
- **method** `public AmbienceFXSound(@Nonnull AmbienceFXSound other)`
- **method** `new AmbienceFXSound()`
- **method** `new AmbienceFXSound()`
- **method** `public AmbienceFXSound()`
- **method** `AmbienceFXSound clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AmbienceFXSound deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 11)`
- **ctor** `deserialize(buf, offset + 19)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 27 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 6)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.frequency != null)`
- **ctor** `if(this.radius != null)`
- **ctor** `if(obj instanceof AmbienceFXSound)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.soundEventIndex)`
- **ctor** `writeIntLE(this.blockSoundSetIndex)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(8)`

