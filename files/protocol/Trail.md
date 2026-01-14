# protocol/Trail.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Trail.java`

## Types

### class `Trail`

```java
public class Trail
```

#### Fields

- `Trail copy`
- `return copy`
- `Edge end`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int frameLifeSpan`  
  _public_
- `Range frameRange`  
  _public_
- `Vector2i frameSize`  
  _public_
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `IntersectionHighlight intersectionHighlight`  
  _public_
- `int lifeSpan`  
  _public_
- `float lightInfluence`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `Trail obj`
- `return obj`
- `Trail other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `FXRenderMode renderMode`  
  _public_
- `float roll`  
  _public_
- `int size`
- `return size`
- `int sl`
- `int sl`
- `boolean smooth`  
  _public_
- `Edge start`  
  _public_
- `int startPos`
- `String texture`  
  _public_
- `int textureLen`
- `int textureLen`
- `int textureOffset`
- `int textureOffsetSlot`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `Trail clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Trail deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 9)`
- **ctor** `deserialize(buf, offset + 18)`
- **ctor** `deserialize(buf, offset + 32)`
- **ctor** `deserialize(buf, offset + 41)`
- **ctor** `deserialize(buf, offset + 49)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 69 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Texture")`
- **ctor** `error("Offset out of bounds for Texture")`
- **ctor** `error("Invalid string length for Texture")`
- **ctor** `error("Texture exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Texture")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getFloatLE(offset + 27)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 57)`
- **ctor** `getIntLE(offset + 61)`
- **ctor** `getIntLE(offset + 65)`
- **ctor** `getIntLE(offset + 61)`
- **ctor** `getIntLE(offset + 65)`
- **ctor** `getIntLE(offset + 61)`
- **ctor** `getIntLE(offset + 65)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.start != null)`
- **ctor** `if(this.end != null)`
- **ctor** `if(this.intersectionHighlight != null)`
- **ctor** `if(this.frameSize != null)`
- **ctor** `if(this.frameRange != null)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.texture != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(textureOffset < 0)`
- **ctor** `if(textureLen < 0)`
- **ctor** `if(textureLen > 4096000)`
- **ctor** `if(obj instanceof Trail)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Texture", textureLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(textureOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringSize(this.texture)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **ctor** `stringTooLong("Texture", textureLen, 4096000)`
- **method** `public Trail(@Nullable String id, @Nullable String texture, int lifeSpan, float roll, @Nullable Edge start, @Nullable Edge end, float lightInfluence, @Nonnull FXRenderMode renderMode, @Nullable IntersectionHighlight intersectionHighlight, boolean smooth, @Nullable Vector2i frameSize, @Nullable Range frameRange, int frameLifeSpan)`
- **method** `public Trail(@Nonnull Trail other)`
- **method** `new Trail()`
- **method** `new Trail()`
- **method** `public Trail()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.smooth ? 1 : 0)`
- **ctor** `writeFloatLE(this.roll)`
- **ctor** `writeFloatLE(this.lightInfluence)`
- **ctor** `writeIntLE(this.lifeSpan)`
- **ctor** `writeIntLE(this.frameLifeSpan)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeVarString(buf, this.texture, 4096000)`
- **ctor** `writeZero(9)`
- **ctor** `writeZero(9)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(8)`

