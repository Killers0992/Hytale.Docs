# protocol/RequiredBlockFaceSupport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/RequiredBlockFaceSupport.java`

## Types

### class `RequiredBlockFaceSupport`

```java
public class RequiredBlockFaceSupport
```

#### Fields

- `boolean allowSupportPropagation`  
  _public_
- `int arrLen`
- `< arrLen`
- `String blockSetId`  
  _public_
- `int blockSetIdLen`
- `int blockSetIdLen`
- `int blockSetIdOffset`
- `int blockSetIdOffsetSlot`
- `int blockTypeId`  
  _public_
- `RequiredBlockFaceSupport copy`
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
- `int fieldOffset2`
- `int fieldOffset3`
- `Vector3i[] filler`  
  _public_
- `int fillerCount`
- `< fillerCount`
- `int fillerCount`
- `int fillerOffset`
- `int fillerOffsetSlot`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int fluidId`  
  _public_
- `int i`
- `int i`
- `SupportMatch matchSelf`  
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
- `RequiredBlockFaceSupport obj`
- `return obj`
- `RequiredBlockFaceSupport other`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `int result`
- `return result`
- `boolean rotate`  
  _public_
- `String selfFaceType`  
  _public_
- `int selfFaceTypeLen`
- `int selfFaceTypeLen`
- `int selfFaceTypeOffset`
- `int selfFaceTypeOffsetSlot`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int startPos`
- `SupportMatch support`  
  _public_
- `int tagIndex`  
  _public_
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`

#### Methods / Constructors

- **ctor** `arrayTooLong("Filler", fillerCount, 4096000)`
- **ctor** `arrayTooLong("Filler", this.filler.length, 4096000)`
- **method** `RequiredBlockFaceSupport clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos3)`
- **method** `int computeSize()`  
  _public_
- **method** `RequiredBlockFaceSupport deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 33 bytes")`
- **ctor** `error("Invalid offset for FaceType")`
- **ctor** `error("Offset out of bounds for FaceType")`
- **ctor** `error("Invalid string length for FaceType")`
- **ctor** `error("FaceType exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading FaceType")`
- **ctor** `error("Invalid offset for SelfFaceType")`
- **ctor** `error("Offset out of bounds for SelfFaceType")`
- **ctor** `error("Invalid string length for SelfFaceType")`
- **ctor** `error("SelfFaceType exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading SelfFaceType")`
- **ctor** `error("Invalid offset for BlockSetId")`
- **ctor** `error("Offset out of bounds for BlockSetId")`
- **ctor** `error("Invalid string length for BlockSetId")`
- **ctor** `error("BlockSetId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading BlockSetId")`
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
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 29)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 29)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 29)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.faceType)`
- **ctor** `hashCode(this.selfFaceType)`
- **ctor** `hashCode(this.blockSetId)`
- **ctor** `hashCode(this.blockTypeId)`
- **ctor** `hashCode(this.tagIndex)`
- **ctor** `hashCode(this.fluidId)`
- **ctor** `hashCode(this.support)`
- **ctor** `hashCode(this.matchSelf)`
- **ctor** `hashCode(this.allowSupportPropagation)`
- **ctor** `hashCode(this.rotate)`
- **ctor** `if(this.faceType != null)`
- **ctor** `if(this.selfFaceType != null)`
- **ctor** `if(this.blockSetId != null)`
- **ctor** `if(this.filler != null)`
- **ctor** `if(faceTypeOffset < 0)`
- **ctor** `if(faceTypeLen < 0)`
- **ctor** `if(faceTypeLen > 4096000)`
- **ctor** `if(selfFaceTypeOffset < 0)`
- **ctor** `if(selfFaceTypeLen < 0)`
- **ctor** `if(selfFaceTypeLen > 4096000)`
- **ctor** `if(blockSetIdOffset < 0)`
- **ctor** `if(blockSetIdLen < 0)`
- **ctor** `if(blockSetIdLen > 4096000)`
- **ctor** `if(fillerOffset < 0)`
- **ctor** `if(fillerCount < 0)`
- **ctor** `if(fillerCount > 4096000)`
- **ctor** `if(obj instanceof RequiredBlockFaceSupport)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buf, pos3)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("FaceType", faceTypeLen)`
- **ctor** `negativeLength("SelfFaceType", selfFaceTypeLen)`
- **ctor** `negativeLength("BlockSetId", blockSetIdLen)`
- **ctor** `negativeLength("Filler", fillerCount)`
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
- **method** `public RequiredBlockFaceSupport(@Nullable String faceType, @Nullable String selfFaceType, @Nullable String blockSetId, int blockTypeId, int tagIndex, int fluidId, @Nonnull SupportMatch support, @Nonnull SupportMatch matchSelf, boolean allowSupportPropagation, boolean rotate, @Nullable Vector3i[] filler)`
- **method** `public RequiredBlockFaceSupport(@Nonnull RequiredBlockFaceSupport other)`
- **method** `new RequiredBlockFaceSupport()`
- **method** `new RequiredBlockFaceSupport()`
- **method** `public RequiredBlockFaceSupport()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(faceTypeOffsetSlot, -1)`
- **ctor** `setIntLE(selfFaceTypeOffsetSlot, -1)`
- **ctor** `setIntLE(blockSetIdOffsetSlot, -1)`
- **ctor** `setIntLE(fillerOffsetSlot, -1)`
- **ctor** `stringSize(this.faceType)`
- **ctor** `stringSize(this.selfFaceType)`
- **ctor** `stringSize(this.blockSetId)`
- **ctor** `stringTooLong("FaceType", faceTypeLen, 4096000)`
- **ctor** `stringTooLong("SelfFaceType", selfFaceTypeLen, 4096000)`
- **ctor** `stringTooLong("BlockSetId", blockSetIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.filler.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.allowSupportPropagation ? 1 : 0)`
- **ctor** `writeByte(this.rotate ? 1 : 0)`
- **ctor** `writeIntLE(this.blockTypeId)`
- **ctor** `writeIntLE(this.tagIndex)`
- **ctor** `writeIntLE(this.fluidId)`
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
- **ctor** `writeVarString(buf, this.faceType, 4096000)`
- **ctor** `writeVarString(buf, this.selfFaceType, 4096000)`
- **ctor** `writeVarString(buf, this.blockSetId, 4096000)`

