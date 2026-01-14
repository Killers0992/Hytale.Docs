# protocol/BlockFaceSupport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BlockFaceSupport.java`

## Types

### class `BlockFaceSupport`

```java
public class BlockFaceSupport
```

#### Fields

- `int arrLen`
- `< arrLen`
- `BlockFaceSupport copy`
- `return copy`
- `int elemPos`
- `String faceType`  
  _public_
- `int faceTypeLen`
- `int faceTypeLen`
- `int faceTypeOffset`
- `int faceTypeOffsetSlot`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `Vector3i[] filler`  
  _public_
- `int fillerCount`
- `< fillerCount`
- `int fillerCount`
- `int fillerOffset`
- `int fillerOffsetSlot`
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `BlockFaceSupport obj`
- `return obj`
- `BlockFaceSupport other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("Filler", fillerCount, 4096000)`
- **ctor** `arrayTooLong("Filler", this.filler.length, 4096000)`
- **method** `public BlockFaceSupport()`
- **method** `public BlockFaceSupport(@Nullable String faceType, @Nullable Vector3i[] filler)`
- **method** `public BlockFaceSupport(@Nonnull BlockFaceSupport other)`
- **method** `new BlockFaceSupport()`
- **method** `new BlockFaceSupport()`
- **method** `BlockFaceSupport clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **method** `int computeSize()`  
  _public_
- **method** `BlockFaceSupport deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for FaceType")`
- **ctor** `error("Offset out of bounds for FaceType")`
- **ctor** `error("Invalid string length for FaceType")`
- **ctor** `error("FaceType exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading FaceType")`
- **ctor** `error("Invalid offset for Filler")`
- **ctor** `error("Offset out of bounds for Filler")`
- **ctor** `error("Invalid array count for Filler")`
- **ctor** `error("Filler exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Filler")`
- **ctor** `for(int i = 0; i < fillerCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.faceType)`
- **ctor** `if(this.faceType != null)`
- **ctor** `if(this.filler != null)`
- **ctor** `if(faceTypeOffset < 0)`
- **ctor** `if(faceTypeLen < 0)`
- **ctor** `if(faceTypeLen > 4096000)`
- **ctor** `if(fillerOffset < 0)`
- **ctor** `if(fillerCount < 0)`
- **ctor** `if(fillerCount > 4096000)`
- **ctor** `if(obj instanceof BlockFaceSupport)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("FaceType", faceTypeLen)`
- **ctor** `negativeLength("Filler", fillerCount)`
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
- **ctor** `setIntLE(faceTypeOffsetSlot, -1)`
- **ctor** `setIntLE(fillerOffsetSlot, -1)`
- **ctor** `stringSize(this.faceType)`
- **ctor** `stringTooLong("FaceType", faceTypeLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.filler.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.faceType, 4096000)`

