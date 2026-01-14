# protocol/ModelAttachment.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ModelAttachment.java`

## Types

### class `ModelAttachment`

```java
public class ModelAttachment
```

#### Fields

- `ModelAttachment copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String gradientId`  
  _public_
- `int gradientIdLen`
- `int gradientIdLen`
- `int gradientIdOffset`
- `int gradientIdOffsetSlot`
- `String gradientSet`  
  _public_
- `int gradientSetLen`
- `int gradientSetLen`
- `int gradientSetOffset`
- `int gradientSetOffsetSlot`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `String model`  
  _public_
- `int modelLen`
- `int modelLen`
- `int modelOffset`
- `int modelOffsetSlot`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ModelAttachment obj`
- `return obj`
- `ModelAttachment other`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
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
- `int varPos2`
- `int varPos3`

#### Methods / Constructors

- **method** `ModelAttachment clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ModelAttachment deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 17 bytes")`
- **ctor** `error("Invalid offset for Model")`
- **ctor** `error("Offset out of bounds for Model")`
- **ctor** `error("Invalid string length for Model")`
- **ctor** `error("Model exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Model")`
- **ctor** `error("Invalid offset for Texture")`
- **ctor** `error("Offset out of bounds for Texture")`
- **ctor** `error("Invalid string length for Texture")`
- **ctor** `error("Texture exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Texture")`
- **ctor** `error("Invalid offset for GradientSet")`
- **ctor** `error("Offset out of bounds for GradientSet")`
- **ctor** `error("Invalid string length for GradientSet")`
- **ctor** `error("GradientSet exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading GradientSet")`
- **ctor** `error("Invalid offset for GradientId")`
- **ctor** `error("Offset out of bounds for GradientId")`
- **ctor** `error("Invalid string length for GradientId")`
- **ctor** `error("GradientId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading GradientId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `hash(new Object[] { this.model, this.texture, this.gradientSet, this.gradientId })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.model != null)`
- **ctor** `if(this.texture != null)`
- **ctor** `if(this.gradientSet != null)`
- **ctor** `if(this.gradientId != null)`
- **ctor** `if(modelOffset < 0)`
- **ctor** `if(modelLen < 0)`
- **ctor** `if(modelLen > 4096000)`
- **ctor** `if(textureOffset < 0)`
- **ctor** `if(textureLen < 0)`
- **ctor** `if(textureLen > 4096000)`
- **ctor** `if(gradientSetOffset < 0)`
- **ctor** `if(gradientSetLen < 0)`
- **ctor** `if(gradientSetLen > 4096000)`
- **ctor** `if(gradientIdOffset < 0)`
- **ctor** `if(gradientIdLen < 0)`
- **ctor** `if(gradientIdLen > 4096000)`
- **ctor** `if(obj instanceof ModelAttachment)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **method** `public ModelAttachment()`
- **method** `public ModelAttachment(@Nullable String model, @Nullable String texture, @Nullable String gradientSet, @Nullable String gradientId)`
- **method** `public ModelAttachment(@Nonnull ModelAttachment other)`
- **method** `new ModelAttachment()`
- **method** `new ModelAttachment()`
- **ctor** `negativeLength("Model", modelLen)`
- **ctor** `negativeLength("Texture", textureLen)`
- **ctor** `negativeLength("GradientSet", gradientSetLen)`
- **ctor** `negativeLength("GradientId", gradientIdLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos3, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(modelOffsetSlot, -1)`
- **ctor** `setIntLE(textureOffsetSlot, -1)`
- **ctor** `setIntLE(gradientSetOffsetSlot, -1)`
- **ctor** `setIntLE(gradientIdOffsetSlot, -1)`
- **ctor** `stringSize(this.model)`
- **ctor** `stringSize(this.texture)`
- **ctor** `stringSize(this.gradientSet)`
- **ctor** `stringSize(this.gradientId)`
- **ctor** `stringTooLong("Model", modelLen, 4096000)`
- **ctor** `stringTooLong("Texture", textureLen, 4096000)`
- **ctor** `stringTooLong("GradientSet", gradientSetLen, 4096000)`
- **ctor** `stringTooLong("GradientId", gradientIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.model, 4096000)`
- **ctor** `writeVarString(buf, this.texture, 4096000)`
- **ctor** `writeVarString(buf, this.gradientSet, 4096000)`
- **ctor** `writeVarString(buf, this.gradientId, 4096000)`

