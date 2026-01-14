# protocol/packets/world/PlaySoundEventEntity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/PlaySoundEventEntity.java`

## Types

### class `PlaySoundEventEntity`

```java
public class PlaySoundEventEntity implements Packet /* */
```

#### Fields

- `PlaySoundEventEntity copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int networkId`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `PlaySoundEventEntity obj`
- `return obj`
- `PlaySoundEventEntity other`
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

- **method** `PlaySoundEventEntity clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `PlaySoundEventEntity deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 16 bytes")`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 12)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof PlaySoundEventEntity)`
- **method** `public PlaySoundEventEntity()`
- **method** `public PlaySoundEventEntity(int soundEventIndex, int networkId, float volumeModifier, float pitchModifier)`
- **method** `public PlaySoundEventEntity(@Nonnull PlaySoundEventEntity other)`
- **method** `new PlaySoundEventEntity()`
- **method** `new PlaySoundEventEntity()`
- **ctor** `return(this.soundEventIndex == other.soundEventIndex && this.networkId == other.networkId && this.volumeModifier == other.volumeModifier && this.pitchModifier == other.pitchModifier)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.volumeModifier)`
- **ctor** `writeFloatLE(this.pitchModifier)`
- **ctor** `writeIntLE(this.soundEventIndex)`
- **ctor** `writeIntLE(this.networkId)`

