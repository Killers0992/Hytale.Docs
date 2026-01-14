# protocol/ModelOverride.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ModelOverride.java`

## Types

### class `ModelOverride`

```java
public class ModelOverride
```

#### Fields

- `AnimationSet> animationSets`
- `int animationSetsCount`
- `< animationSetsCount`
- `int animationSetsCount`
- `< animationSetsCount`
- `int animationSetsOffset`
- `int animationSetsOffsetSlot`
- `int animationSetsSize`
- `ModelOverride copy`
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
- `String key`
- `int keyLen`
- `int keyLen`
- `int keyVarLen`
- `AnimationSet> m`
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
- `ModelOverride obj`
- `return obj`
- `ModelOverride other`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int size`
- `return size`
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
- `AnimationSet val`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`

#### Methods / Constructors

- **method** `ModelOverride clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `ModelOverride deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("AnimationSets", animationSetsCount, 4096000)`
- **ctor** `duplicateKey("animationSets", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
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
- **ctor** `error("Invalid offset for AnimationSets")`
- **ctor** `error("Offset out of bounds for AnimationSets")`
- **ctor** `error("Invalid dictionary count for AnimationSets")`
- **ctor** `error("AnimationSets exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < animationSetsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < animationSetsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `hash(new Object[] { this.model, this.texture, this.animationSets })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.model != null)`
- **ctor** `if(this.texture != null)`
- **ctor** `if(this.animationSets != null)`
- **ctor** `if(modelOffset < 0)`
- **ctor** `if(modelLen < 0)`
- **ctor** `if(modelLen > 4096000)`
- **ctor** `if(textureOffset < 0)`
- **ctor** `if(textureLen < 0)`
- **ctor** `if(textureLen > 4096000)`
- **ctor** `if(animationSetsOffset < 0)`
- **ctor** `if(animationSetsCount < 0)`
- **ctor** `if(animationSetsCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(this.animationSets != null)`
- **ctor** `if(obj instanceof ModelOverride)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, dictPos)`
- **ctor** `length(buf, pos2)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **method** `public ModelOverride(@Nullable String model, @Nullable String texture, @Nullable Map<String, AnimationSet> animationSets)`
- **method** `public ModelOverride()`
- **method** `public ModelOverride(@Nonnull ModelOverride other)`
- **method** `new ModelOverride()`
- **method** `new ModelOverride()`
- **ctor** `negativeLength("Model", modelLen)`
- **ctor** `negativeLength("Texture", textureLen)`
- **ctor** `negativeLength("AnimationSets", animationSetsCount)`
- **ctor** `negativeLength("key", keyLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, dictPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, dictPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(modelOffsetSlot, -1)`
- **ctor** `setIntLE(textureOffsetSlot, -1)`
- **ctor** `setIntLE(animationSetsOffsetSlot, -1)`
- **ctor** `stringSize(this.model)`
- **ctor** `stringSize(this.texture)`
- **ctor** `stringTooLong("Model", modelLen, 4096000)`
- **ctor** `stringTooLong("Texture", textureLen, 4096000)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.model, 4096000)`
- **ctor** `writeVarString(buf, this.texture, 4096000)`

