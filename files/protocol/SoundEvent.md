# protocol/SoundEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/SoundEvent.java`

## Types

### class `SoundEvent`

```java
public class SoundEvent
```

#### Fields

- `float ambientDuckingVolume`  
  _public_
- `int arrLen`
- `< arrLen`
- `int audioCategory`  
  _public_
- `SoundEvent copy`
- `return copy`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `SoundEventLayer[] layers`  
  _public_
- `int layersCount`
- `< layersCount`
- `int layersCount`
- `< layersCount`
- `int layersOffset`
- `int layersOffsetSlot`
- `int layersSize`
- `int MAX_SIZE`  
  _final_
- `float maxDistance`  
  _public_
- `int maxEnd`
- `return maxEnd`
- `int maxInstance`  
  _public_
- `float musicDuckingVolume`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `SoundEvent obj`
- `return obj`
- `SoundEvent other`
- `float pitch`  
  _public_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `boolean preventSoundInterruption`  
  _public_
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `float startAttenuationDistance`  
  _public_
- `int startPos`
- `ValidationResult structResult`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `float volume`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("Layers", layersCount, 4096000)`
- **ctor** `arrayTooLong("Layers", this.layers.length, 4096000)`
- **method** `SoundEvent clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `SoundEvent deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 42 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Layers")`
- **ctor** `error("Offset out of bounds for Layers")`
- **ctor** `error("Invalid array count for Layers")`
- **ctor** `error("Layers exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < layersCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < layersCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getFloatLE(offset + 9)`
- **ctor** `getFloatLE(offset + 13)`
- **ctor** `getFloatLE(offset + 22)`
- **ctor** `getFloatLE(offset + 26)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 30)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.id)`
- **ctor** `hashCode(this.volume)`
- **ctor** `hashCode(this.pitch)`
- **ctor** `hashCode(this.musicDuckingVolume)`
- **ctor** `hashCode(this.ambientDuckingVolume)`
- **ctor** `hashCode(this.maxInstance)`
- **ctor** `hashCode(this.preventSoundInterruption)`
- **ctor** `hashCode(this.startAttenuationDistance)`
- **ctor** `hashCode(this.maxDistance)`
- **ctor** `hashCode(this.audioCategory)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.layers != null)`
- **ctor** `if(this.layers != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(layersOffset < 0)`
- **ctor** `if(layersCount < 0)`
- **ctor** `if(layersCount > 4096000)`
- **ctor** `if(obj instanceof SoundEvent)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Layers", layersCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(layersOffsetSlot, -1)`
- **method** `public SoundEvent()`
- **method** `public SoundEvent(@Nullable String id, float volume, float pitch, float musicDuckingVolume, float ambientDuckingVolume, int maxInstance, boolean preventSoundInterruption, float startAttenuationDistance, float maxDistance, @Nullable SoundEventLayer[] layers, int audioCategory)`
- **method** `public SoundEvent(@Nonnull SoundEvent other)`
- **method** `new SoundEvent()`
- **method** `new SoundEvent()`
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.layers.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.preventSoundInterruption ? 1 : 0)`
- **ctor** `writeFloatLE(this.volume)`
- **ctor** `writeFloatLE(this.pitch)`
- **ctor** `writeFloatLE(this.musicDuckingVolume)`
- **ctor** `writeFloatLE(this.ambientDuckingVolume)`
- **ctor** `writeFloatLE(this.startAttenuationDistance)`
- **ctor** `writeFloatLE(this.maxDistance)`
- **ctor** `writeIntLE(this.maxInstance)`
- **ctor** `writeIntLE(this.audioCategory)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`

