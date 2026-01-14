# protocol/packets/world/PlaySoundEvent3D.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/PlaySoundEvent3D.java`

## Types

### class `PlaySoundEvent3D`

```java
public class PlaySoundEvent3D implements Packet /* */
```

#### Fields

- `SoundCategory category`  
  _public_
- `PlaySoundEvent3D copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `PlaySoundEvent3D obj`
- `return obj`
- `PlaySoundEvent3D other`
- `int PACKET_ID`  
  _final_
- `float pitchModifier`  
  _public_
- `Position position`  
  _public_
- `int soundEventIndex`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `float volumeModifier`  
  _public_

#### Methods / Constructors

- **method** `PlaySoundEvent3D clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `PlaySoundEvent3D deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 6)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 38 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 30)`
- **ctor** `getFloatLE(offset + 34)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.position != null)`
- **ctor** `if(obj instanceof PlaySoundEvent3D)`
- **method** `public PlaySoundEvent3D(int soundEventIndex, @Nonnull SoundCategory category, @Nullable Position position, float volumeModifier, float pitchModifier)`
- **method** `public PlaySoundEvent3D(@Nonnull PlaySoundEvent3D other)`
- **method** `new PlaySoundEvent3D()`
- **method** `new PlaySoundEvent3D()`
- **method** `public PlaySoundEvent3D()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.volumeModifier)`
- **ctor** `writeFloatLE(this.pitchModifier)`
- **ctor** `writeIntLE(this.soundEventIndex)`
- **ctor** `writeZero(24)`

