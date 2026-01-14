# protocol/BlockTextures.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BlockTextures.java`

## Types

### class `BlockTextures`

```java
public class BlockTextures
```

#### Fields

- `String back`  
  _public_
- `int backLen`
- `int backLen`
- `int backOffset`
- `int backOffsetSlot`
- `String bottom`  
  _public_
- `int bottomLen`
- `int bottomLen`
- `int bottomOffset`
- `int bottomOffsetSlot`
- `BlockTextures copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `int fieldOffset5`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String front`  
  _public_
- `int frontLen`
- `int frontLen`
- `int frontOffset`
- `int frontOffsetSlot`
- `String left`  
  _public_
- `int leftLen`
- `int leftLen`
- `int leftOffset`
- `int leftOffsetSlot`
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
- `BlockTextures obj`
- `return obj`
- `BlockTextures other`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `int pos4`
- `int pos5`
- `String right`  
  _public_
- `int rightLen`
- `int rightLen`
- `int rightOffset`
- `int rightOffsetSlot`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
- `int startPos`
- `String top`  
  _public_
- `int topLen`
- `int topLen`
- `int topOffset`
- `int topOffsetSlot`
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
- `int varPos4`
- `int varPos5`
- `float weight`  
  _public_

#### Methods / Constructors

- **method** `public BlockTextures(@Nullable String top, @Nullable String bottom, @Nullable String front, @Nullable String back, @Nullable String left, @Nullable String right, float weight)`
- **method** `public BlockTextures()`
- **method** `public BlockTextures(@Nonnull BlockTextures other)`
- **method** `new BlockTextures()`
- **method** `new BlockTextures()`
- **method** `BlockTextures clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BlockTextures deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 29 bytes")`
- **ctor** `error("Invalid offset for Top")`
- **ctor** `error("Offset out of bounds for Top")`
- **ctor** `error("Invalid string length for Top")`
- **ctor** `error("Top exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Top")`
- **ctor** `error("Invalid offset for Bottom")`
- **ctor** `error("Offset out of bounds for Bottom")`
- **ctor** `error("Invalid string length for Bottom")`
- **ctor** `error("Bottom exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Bottom")`
- **ctor** `error("Invalid offset for Front")`
- **ctor** `error("Offset out of bounds for Front")`
- **ctor** `error("Invalid string length for Front")`
- **ctor** `error("Front exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Front")`
- **ctor** `error("Invalid offset for Back")`
- **ctor** `error("Offset out of bounds for Back")`
- **ctor** `error("Invalid string length for Back")`
- **ctor** `error("Back exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Back")`
- **ctor** `error("Invalid offset for Left")`
- **ctor** `error("Offset out of bounds for Left")`
- **ctor** `error("Invalid string length for Left")`
- **ctor** `error("Left exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Left")`
- **ctor** `error("Invalid offset for Right")`
- **ctor** `error("Offset out of bounds for Right")`
- **ctor** `error("Invalid string length for Right")`
- **ctor** `error("Right exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Right")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 25)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.top != null)`
- **ctor** `if(this.bottom != null)`
- **ctor** `if(this.front != null)`
- **ctor** `if(this.back != null)`
- **ctor** `if(this.left != null)`
- **ctor** `if(this.right != null)`
- **ctor** `if(topOffset < 0)`
- **ctor** `if(topLen < 0)`
- **ctor** `if(topLen > 4096000)`
- **ctor** `if(bottomOffset < 0)`
- **ctor** `if(bottomLen < 0)`
- **ctor** `if(bottomLen > 4096000)`
- **ctor** `if(frontOffset < 0)`
- **ctor** `if(frontLen < 0)`
- **ctor** `if(frontLen > 4096000)`
- **ctor** `if(backOffset < 0)`
- **ctor** `if(backLen < 0)`
- **ctor** `if(backLen > 4096000)`
- **ctor** `if(leftOffset < 0)`
- **ctor** `if(leftLen < 0)`
- **ctor** `if(leftLen > 4096000)`
- **ctor** `if(rightOffset < 0)`
- **ctor** `if(rightLen < 0)`
- **ctor** `if(rightLen > 4096000)`
- **ctor** `if(obj instanceof BlockTextures)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Top", topLen)`
- **ctor** `negativeLength("Bottom", bottomLen)`
- **ctor** `negativeLength("Front", frontLen)`
- **ctor** `negativeLength("Back", backLen)`
- **ctor** `negativeLength("Left", leftLen)`
- **ctor** `negativeLength("Right", rightLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, varPos4)`
- **ctor** `peek(buf, varPos5)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buf, pos4)`
- **ctor** `peek(buf, pos5)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos3, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos4, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos5, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(topOffsetSlot, -1)`
- **ctor** `setIntLE(bottomOffsetSlot, -1)`
- **ctor** `setIntLE(frontOffsetSlot, -1)`
- **ctor** `setIntLE(backOffsetSlot, -1)`
- **ctor** `setIntLE(leftOffsetSlot, -1)`
- **ctor** `setIntLE(rightOffsetSlot, -1)`
- **ctor** `stringSize(this.top)`
- **ctor** `stringSize(this.bottom)`
- **ctor** `stringSize(this.front)`
- **ctor** `stringSize(this.back)`
- **ctor** `stringSize(this.left)`
- **ctor** `stringSize(this.right)`
- **ctor** `stringTooLong("Top", topLen, 4096000)`
- **ctor** `stringTooLong("Bottom", bottomLen, 4096000)`
- **ctor** `stringTooLong("Front", frontLen, 4096000)`
- **ctor** `stringTooLong("Back", backLen, 4096000)`
- **ctor** `stringTooLong("Left", leftLen, 4096000)`
- **ctor** `stringTooLong("Right", rightLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.weight)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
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
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.top, 4096000)`
- **ctor** `writeVarString(buf, this.bottom, 4096000)`
- **ctor** `writeVarString(buf, this.front, 4096000)`
- **ctor** `writeVarString(buf, this.back, 4096000)`
- **ctor** `writeVarString(buf, this.left, 4096000)`
- **ctor** `writeVarString(buf, this.right, 4096000)`

