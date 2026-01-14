# protocol/ItemPlayerAnimations.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemPlayerAnimations.java`

## Types

### class `ItemPlayerAnimations`

```java
public class ItemPlayerAnimations
```

#### Fields

- `ItemAnimation> animations`
- `int animationsCount`
- `< animationsCount`
- `int animationsCount`
- `< animationsCount`
- `int animationsOffset`
- `int animationsOffsetSlot`
- `int animationsSize`
- `CameraSettings camera`  
  _public_
- `int cameraOffset`
- `int cameraOffsetSlot`
- `ValidationResult cameraResult`
- `ItemPlayerAnimations copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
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
- `String key`
- `int keyLen`
- `int keyLen`
- `int keyVarLen`
- `ItemAnimation> m`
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
- `ItemPlayerAnimations obj`
- `return obj`
- `ItemPlayerAnimations other`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `ItemPullbackConfiguration pullbackConfig`  
  _public_
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `return true`
- `boolean useFirstPersonOverride`  
  _public_
- `ItemAnimation val`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `WiggleWeights wiggleWeights`  
  _public_

#### Methods / Constructors

- **method** `ItemPlayerAnimations clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `ItemPlayerAnimations deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 41)`
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `deserialize(buf, varPos2)`
- **ctor** `dictionaryTooLarge("Animations", animationsCount, 4096000)`
- **ctor** `duplicateKey("animations", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 103 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Animations")`
- **ctor** `error("Offset out of bounds for Animations")`
- **ctor** `error("Invalid dictionary count for Animations")`
- **ctor** `error("Animations exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Invalid offset for Camera")`
- **ctor** `error("Offset out of bounds for Camera")`
- **ctor** `for(int i = 0; i < animationsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < animationsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 91)`
- **ctor** `getIntLE(offset + 95)`
- **ctor** `getIntLE(offset + 99)`
- **ctor** `getIntLE(offset + 91)`
- **ctor** `getIntLE(offset + 95)`
- **ctor** `getIntLE(offset + 99)`
- **ctor** `getIntLE(offset + 91)`
- **ctor** `getIntLE(offset + 95)`
- **ctor** `getIntLE(offset + 99)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.wiggleWeights != null)`
- **ctor** `if(this.pullbackConfig != null)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.camera != null)`
- **ctor** `if(this.animations != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(animationsOffset < 0)`
- **ctor** `if(animationsCount < 0)`
- **ctor** `if(animationsCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(cameraOffset < 0)`
- **ctor** `if(this.animations != null)`
- **ctor** `if(obj instanceof ItemPlayerAnimations)`
- **method** `public ItemPlayerAnimations(@Nullable String id, @Nullable Map<String, ItemAnimation> animations, @Nullable WiggleWeights wiggleWeights, @Nullable CameraSettings camera, @Nullable ItemPullbackConfiguration pullbackConfig, boolean useFirstPersonOverride)`
- **method** `public ItemPlayerAnimations()`
- **method** `public ItemPlayerAnimations(@Nonnull ItemPlayerAnimations other)`
- **method** `new ItemPlayerAnimations()`
- **method** `new ItemPlayerAnimations()`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, dictPos)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Animations", animationsCount)`
- **ctor** `negativeLength("key", keyLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, dictPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, dictPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(animationsOffsetSlot, -1)`
- **ctor** `setIntLE(cameraOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.useFirstPersonOverride ? 1 : 0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeZero(40)`
- **ctor** `writeZero(49)`

