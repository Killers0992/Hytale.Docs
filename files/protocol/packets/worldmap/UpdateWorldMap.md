# protocol/packets/worldmap/UpdateWorldMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/worldmap/UpdateWorldMap.java`

## Types

### class `UpdateWorldMap`

```java
public class UpdateWorldMap implements Packet /* */
```

#### Fields

- `MapMarker[] addedMarkers`  
  _public_
- `int addedMarkersCount`
- `< addedMarkersCount`
- `int addedMarkersCount`
- `< addedMarkersCount`
- `int addedMarkersOffset`
- `int addedMarkersOffsetSlot`
- `int addedMarkersSize`
- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `MapChunk[] chunks`  
  _public_
- `int chunksCount`
- `< chunksCount`
- `int chunksCount`
- `< chunksCount`
- `int chunksOffset`
- `int chunksOffsetSlot`
- `int chunksSize`
- `UpdateWorldMap copy`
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
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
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
- `UpdateWorldMap obj`
- `return obj`
- `UpdateWorldMap other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `String[] removedMarkers`  
  _public_
- `int removedMarkersCount`
- `< removedMarkersCount`
- `int removedMarkersCount`
- `< removedMarkersCount`
- `int removedMarkersOffset`
- `int removedMarkersOffsetSlot`
- `int removedMarkersSize`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `int strLen`
- `int strLen`
- `ValidationResult structResult`
- `ValidationResult structResult`
- `int strVarLen`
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

#### Methods / Constructors

- **ctor** `arrayTooLong("Chunks", chunksCount, 4096000)`
- **ctor** `arrayTooLong("AddedMarkers", addedMarkersCount, 4096000)`
- **ctor** `arrayTooLong("RemovedMarkers", removedMarkersCount, 4096000)`
- **ctor** `arrayTooLong("Chunks", this.chunks.length, 4096000)`
- **ctor** `arrayTooLong("AddedMarkers", this.addedMarkers.length, 4096000)`
- **ctor** `arrayTooLong("RemovedMarkers", this.removedMarkers.length, 4096000)`
- **method** `UpdateWorldMap clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `UpdateWorldMap deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for Chunks")`
- **ctor** `error("Offset out of bounds for Chunks")`
- **ctor** `error("Invalid array count for Chunks")`
- **ctor** `error("Chunks exceeds max length 4096000")`
- **ctor** `error("Invalid offset for AddedMarkers")`
- **ctor** `error("Offset out of bounds for AddedMarkers")`
- **ctor** `error("Invalid array count for AddedMarkers")`
- **ctor** `error("AddedMarkers exceeds max length 4096000")`
- **ctor** `error("Invalid offset for RemovedMarkers")`
- **ctor** `error("Offset out of bounds for RemovedMarkers")`
- **ctor** `error("Invalid array count for RemovedMarkers")`
- **ctor** `error("RemovedMarkers exceeds max length 4096000")`
- **ctor** `error("Invalid string length in RemovedMarkers")`
- **ctor** `error("Buffer overflow reading string in RemovedMarkers")`
- **ctor** `for(int i = 0; i < chunksCount; i++)`
- **ctor** `for(int i = 0; i < addedMarkersCount; i++)`
- **ctor** `for(int i = 0; i < removedMarkersCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < chunksCount; i++)`
- **ctor** `for(int i = 0; i < addedMarkersCount; i++)`
- **ctor** `for(int i = 0; i < removedMarkersCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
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
- **ctor** `if(this.chunks != null)`
- **ctor** `if(this.addedMarkers != null)`
- **ctor** `if(this.removedMarkers != null)`
- **ctor** `if(this.chunks != null)`
- **ctor** `if(this.addedMarkers != null)`
- **ctor** `if(this.removedMarkers != null)`
- **ctor** `if(chunksOffset < 0)`
- **ctor** `if(chunksCount < 0)`
- **ctor** `if(chunksCount > 4096000)`
- **ctor** `if(addedMarkersOffset < 0)`
- **ctor** `if(addedMarkersCount < 0)`
- **ctor** `if(addedMarkersCount > 4096000)`
- **ctor** `if(removedMarkersOffset < 0)`
- **ctor** `if(removedMarkersCount < 0)`
- **ctor** `if(removedMarkersCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(obj instanceof UpdateWorldMap)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buf, pos2)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Chunks", chunksCount)`
- **ctor** `negativeLength("AddedMarkers", addedMarkersCount)`
- **ctor** `negativeLength("RemovedMarkers", removedMarkersCount)`
- **ctor** `negativeLength("removedMarkers[" + i + "]", strLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, elemPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(chunksOffsetSlot, -1)`
- **ctor** `setIntLE(addedMarkersOffsetSlot, -1)`
- **ctor** `setIntLE(removedMarkersOffsetSlot, -1)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("removedMarkers[" + i + "]", strLen, 4096000)`
- **method** `public UpdateWorldMap()`
- **method** `public UpdateWorldMap(@Nullable MapChunk[] chunks, @Nullable MapMarker[] addedMarkers, @Nullable String[] removedMarkers)`
- **method** `public UpdateWorldMap(@Nonnull UpdateWorldMap other)`
- **method** `new UpdateWorldMap()`
- **method** `new UpdateWorldMap()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.chunks.length)`
- **ctor** `write(buf, this.addedMarkers.length)`
- **ctor** `write(buf, this.removedMarkers.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, item, 4096000)`

