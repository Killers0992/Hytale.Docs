# protocol/Cloud.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Cloud.java`

## Types

### class `Cloud`

```java
public class Cloud
```

#### Fields

- `ColorAlpha> colors`
- `int colorsCount`
- `< colorsCount`
- `int colorsCount`
- `< colorsCount`
- `int colorsOffset`
- `int colorsOffsetSlot`
- `Cloud copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictLen`
- `< dictLen`
- `int dictPos`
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
- `int i`
- `int i`
- `int i`
- `float key`
- `float key`
- `ColorAlpha> m`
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
- `Cloud obj`
- `return obj`
- `Cloud other`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int size`
- `return size`
- `int sl`
- `Float> speeds`
- `int speedsCount`
- `< speedsCount`
- `int speedsCount`
- `< speedsCount`
- `int speedsOffset`
- `int speedsOffsetSlot`
- `int startPos`
- `String texture`  
  _public_
- `int textureLen`
- `int textureLen`
- `int textureOffset`
- `int textureOffsetSlot`
- `return true`
- `float val`
- `ColorAlpha val`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`

#### Methods / Constructors

- **method** `Cloud clone()`  
  _public_
- **method** `public Cloud(@Nullable String texture, @Nullable Map<Float, Float> speeds, @Nullable Map<Float, ColorAlpha> colors)`
- **method** `public Cloud()`
- **method** `public Cloud(@Nonnull Cloud other)`
- **method** `new Cloud()`
- **method** `new Cloud()`
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos2)`
- **method** `int computeSize()`  
  _public_
- **method** `Cloud deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("Speeds", speedsCount, 4096000)`
- **ctor** `dictionaryTooLarge("Colors", colorsCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for Texture")`
- **ctor** `error("Offset out of bounds for Texture")`
- **ctor** `error("Invalid string length for Texture")`
- **ctor** `error("Texture exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Texture")`
- **ctor** `error("Invalid offset for Speeds")`
- **ctor** `error("Offset out of bounds for Speeds")`
- **ctor** `error("Invalid dictionary count for Speeds")`
- **ctor** `error("Speeds exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `error("Invalid offset for Colors")`
- **ctor** `error("Offset out of bounds for Colors")`
- **ctor** `error("Invalid dictionary count for Colors")`
- **ctor** `error("Colors exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < speedsCount; i++)`
- **ctor** `for(int i = 0; i < colorsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < speedsCount; i++)`
- **ctor** `for(int i = 0; i < colorsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(dictPos)`
- **ctor** `getFloatLE(dictPos)`
- **ctor** `getFloatLE(dictPos)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `hash(new Object[] { this.texture, this.speeds, this.colors })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.texture != null)`
- **ctor** `if(textureOffset < 0)`
- **ctor** `if(textureLen < 0)`
- **ctor** `if(textureLen > 4096000)`
- **ctor** `if(speedsOffset < 0)`
- **ctor** `if(speedsCount < 0)`
- **ctor** `if(speedsCount > 4096000)`
- **ctor** `if(colorsOffset < 0)`
- **ctor** `if(colorsCount < 0)`
- **ctor** `if(colorsCount > 4096000)`
- **ctor** `if(this.colors != null)`
- **ctor** `if(obj instanceof Cloud)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buf, pos2)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Texture", textureLen)`
- **ctor** `negativeLength("Speeds", speedsCount)`
- **ctor** `negativeLength("Colors", colorsCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(textureOffsetSlot, -1)`
- **ctor** `setIntLE(speedsOffsetSlot, -1)`
- **ctor** `setIntLE(colorsOffsetSlot, -1)`
- **ctor** `stringSize(this.texture)`
- **ctor** `stringTooLong("Texture", textureLen, 4096000)`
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
- **ctor** `writeVarString(buf, this.texture, 4096000)`

