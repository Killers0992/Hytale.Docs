# protocol/packets/player/DisplayDebug.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/DisplayDebug.java`

## Types

### class `DisplayDebug`

```java
public class DisplayDebug implements Packet
```

#### Fields

- `int arrLen`
- `int arrLen`
- `Vector3f color`  
  _public_
- `DisplayDebug copy`
- `return copy`
- `boolean fade`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float[] frustumProjection`  
  _public_
- `int frustumProjectionCount`
- `< frustumProjectionCount`
- `int frustumProjectionCount`
- `int frustumProjectionOffset`
- `int frustumProjectionOffsetSlot`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `float[] matrix`  
  _public_
- `int matrixCount`
- `< matrixCount`
- `int matrixCount`
- `int matrixOffset`
- `int matrixOffsetSlot`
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
- `DisplayDebug obj`
- `return obj`
- `DisplayDebug other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `DebugShape shape`  
  _public_
- `int size`
- `return size`
- `int startPos`
- `float time`  
  _public_
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("Matrix", matrixCount, 4096000)`
- **ctor** `arrayTooLong("FrustumProjection", frustumProjectionCount, 4096000)`
- **ctor** `arrayTooLong("Matrix", this.matrix.length, 4096000)`
- **ctor** `arrayTooLong("FrustumProjection", this.frustumProjection.length, 4096000)`
- **method** `DisplayDebug clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `DisplayDebug deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 2)`
- **method** `public DisplayDebug(@Nonnull DebugShape shape, @Nullable float[] matrix, @Nullable Vector3f color, float time, boolean fade, @Nullable float[] frustumProjection)`
- **method** `public DisplayDebug(@Nonnull DisplayDebug other)`
- **method** `new DisplayDebug()`
- **method** `new DisplayDebug()`
- **method** `public DisplayDebug()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 27 bytes")`
- **ctor** `error("Invalid offset for Matrix")`
- **ctor** `error("Offset out of bounds for Matrix")`
- **ctor** `error("Invalid array count for Matrix")`
- **ctor** `error("Matrix exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Matrix")`
- **ctor** `error("Invalid offset for FrustumProjection")`
- **ctor** `error("Offset out of bounds for FrustumProjection")`
- **ctor** `error("Invalid array count for FrustumProjection")`
- **ctor** `error("FrustumProjection exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading FrustumProjection")`
- **ctor** `for(int i = 0; i < matrixCount; i++)`
- **ctor** `for(int i = 0; i < frustumProjectionCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 14)`
- **ctor** `getFloatLE(varPos0 + varIntLen + i * 4)`
- **ctor** `getFloatLE(varPos1 + varIntLen + i * 4)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 23)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 23)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 23)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.shape)`
- **ctor** `hashCode(this.matrix)`
- **ctor** `hashCode(this.color)`
- **ctor** `hashCode(this.time)`
- **ctor** `hashCode(this.fade)`
- **ctor** `hashCode(this.frustumProjection)`
- **ctor** `if(this.color != null)`
- **ctor** `if(this.matrix != null)`
- **ctor** `if(this.frustumProjection != null)`
- **ctor** `if(matrixOffset < 0)`
- **ctor** `if(matrixCount < 0)`
- **ctor** `if(matrixCount > 4096000)`
- **ctor** `if(frustumProjectionOffset < 0)`
- **ctor** `if(frustumProjectionCount < 0)`
- **ctor** `if(frustumProjectionCount > 4096000)`
- **ctor** `if(obj instanceof DisplayDebug)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Matrix", matrixCount)`
- **ctor** `negativeLength("FrustumProjection", frustumProjectionCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(matrixOffsetSlot, -1)`
- **ctor** `setIntLE(frustumProjectionOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.matrix.length)`
- **ctor** `write(buf, this.frustumProjection.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.fade ? 1 : 0)`
- **ctor** `writeFloatLE(this.time)`
- **ctor** `writeFloatLE(item)`
- **ctor** `writeFloatLE(item)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeZero(12)`

