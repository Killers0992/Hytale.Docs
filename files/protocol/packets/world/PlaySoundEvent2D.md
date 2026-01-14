# protocol/packets/world/PlaySoundEvent2D.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/PlaySoundEvent2D.java`

## Types

### class `PlaySoundEvent2D`

```java
public class PlaySoundEvent2D implements Packet /* */
```

#### Fields

- `SoundCategory category`  
  _public_
- `PlaySoundEvent2D copy`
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
- `PlaySoundEvent2D obj`
- `return obj`
- `PlaySoundEvent2D other`
- `int PACKET_ID`  
  _final_
- `float pitchModifier`  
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

- **method** `PlaySoundEvent2D clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `PlaySoundEvent2D deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getFloatLE(offset + 9)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof PlaySoundEvent2D)`
- **method** `public PlaySoundEvent2D(int soundEventIndex, @Nonnull SoundCategory category, float volumeModifier, float pitchModifier)`
- **method** `public PlaySoundEvent2D(@Nonnull PlaySoundEvent2D other)`
- **method** `new PlaySoundEvent2D()`
- **method** `new PlaySoundEvent2D()`
- **method** `public PlaySoundEvent2D()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.volumeModifier)`
- **ctor** `writeFloatLE(this.pitchModifier)`
- **ctor** `writeIntLE(this.soundEventIndex)`

