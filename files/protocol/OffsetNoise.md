# protocol/OffsetNoise.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/OffsetNoise.java`

## Types

### class `OffsetNoise`

```java
public class OffsetNoise
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `OffsetNoise copy`
- `return copy`
- `int elemPos`
- `int elemPos`
- `int elemPos`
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
- `OffsetNoise obj`
- `return obj`
- `OffsetNoise other`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int result`
- `return result`
- `int size`
- `return size`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `NoiseConfig[] x`  
  _public_
- `int xCount`
- `< xCount`
- `int xCount`
- `int xOffset`
- `int xOffsetSlot`
- `NoiseConfig[] y`  
  _public_
- `int yCount`
- `< yCount`
- `int yCount`
- `int yOffset`
- `int yOffsetSlot`
- `NoiseConfig[] z`  
  _public_
- `int zCount`
- `< zCount`
- `int zCount`
- `int zOffset`
- `int zOffsetSlot`

#### Methods / Constructors

- **ctor** `arrayTooLong("X", xCount, 4096000)`
- **ctor** `arrayTooLong("Y", yCount, 4096000)`
- **ctor** `arrayTooLong("Z", zCount, 4096000)`
- **ctor** `arrayTooLong("X", this.x.length, 4096000)`
- **ctor** `arrayTooLong("Y", this.y.length, 4096000)`
- **ctor** `arrayTooLong("Z", this.z.length, 4096000)`
- **method** `OffsetNoise clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **method** `int computeSize()`  
  _public_
- **method** `OffsetNoise deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for X")`
- **ctor** `error("Offset out of bounds for X")`
- **ctor** `error("Invalid array count for X")`
- **ctor** `error("X exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading X")`
- **ctor** `error("Invalid offset for Y")`
- **ctor** `error("Offset out of bounds for Y")`
- **ctor** `error("Invalid array count for Y")`
- **ctor** `error("Y exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Y")`
- **ctor** `error("Invalid offset for Z")`
- **ctor** `error("Offset out of bounds for Z")`
- **ctor** `error("Invalid array count for Z")`
- **ctor** `error("Z exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Z")`
- **ctor** `for(int i = 0; i < xCount; i++)`
- **ctor** `for(int i = 0; i < yCount; i++)`
- **ctor** `for(int i = 0; i < zCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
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
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.x != null)`
- **ctor** `if(this.y != null)`
- **ctor** `if(this.z != null)`
- **ctor** `if(xOffset < 0)`
- **ctor** `if(xCount < 0)`
- **ctor** `if(xCount > 4096000)`
- **ctor** `if(yOffset < 0)`
- **ctor** `if(yCount < 0)`
- **ctor** `if(yCount > 4096000)`
- **ctor** `if(zOffset < 0)`
- **ctor** `if(zCount < 0)`
- **ctor** `if(zCount > 4096000)`
- **ctor** `if(obj instanceof OffsetNoise)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buf, pos2)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("X", xCount)`
- **ctor** `negativeLength("Y", yCount)`
- **ctor** `negativeLength("Z", zCount)`
- **method** `public OffsetNoise()`
- **method** `public OffsetNoise(@Nullable NoiseConfig[] x, @Nullable NoiseConfig[] y, @Nullable NoiseConfig[] z)`
- **method** `public OffsetNoise(@Nonnull OffsetNoise other)`
- **method** `new OffsetNoise()`
- **method** `new OffsetNoise()`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(xOffsetSlot, -1)`
- **ctor** `setIntLE(yOffsetSlot, -1)`
- **ctor** `setIntLE(zOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.x.length)`
- **ctor** `write(buf, this.y.length)`
- **ctor** `write(buf, this.z.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

