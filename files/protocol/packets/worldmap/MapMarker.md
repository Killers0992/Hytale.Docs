# protocol/packets/worldmap/MapMarker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/worldmap/MapMarker.java`

## Types

### class `MapMarker`

```java
public class MapMarker
```

#### Fields

- `int arrLen`
- `< arrLen`
- `ContextMenuItem[] contextMenuItems`  
  _public_
- `int contextMenuItemsCount`
- `< contextMenuItemsCount`
- `int contextMenuItemsCount`
- `< contextMenuItemsCount`
- `int contextMenuItemsOffset`
- `int contextMenuItemsOffsetSlot`
- `int contextMenuItemsSize`
- `MapMarker copy`
- `return copy`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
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
- `String markerImage`  
  _public_
- `int markerImageLen`
- `int markerImageLen`
- `int markerImageOffset`
- `int markerImageOffsetSlot`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `String name`  
  _public_
- `int nameLen`
- `int nameLen`
- `int nameOffset`
- `int nameOffsetSlot`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `MapMarker obj`
- `return obj`
- `MapMarker other`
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
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int startPos`
- `ValidationResult structResult`
- `Transform transform`  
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

- **ctor** `arrayTooLong("ContextMenuItems", contextMenuItemsCount, 4096000)`
- **ctor** `arrayTooLong("ContextMenuItems", this.contextMenuItems.length, 4096000)`
- **method** `MapMarker clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos3)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `MapMarker deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 54 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Name")`
- **ctor** `error("Offset out of bounds for Name")`
- **ctor** `error("Invalid string length for Name")`
- **ctor** `error("Name exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Name")`
- **ctor** `error("Invalid offset for MarkerImage")`
- **ctor** `error("Offset out of bounds for MarkerImage")`
- **ctor** `error("Invalid string length for MarkerImage")`
- **ctor** `error("MarkerImage exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading MarkerImage")`
- **ctor** `error("Invalid offset for ContextMenuItems")`
- **ctor** `error("Offset out of bounds for ContextMenuItems")`
- **ctor** `error("Invalid array count for ContextMenuItems")`
- **ctor** `error("ContextMenuItems exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < contextMenuItemsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < contextMenuItemsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `getIntLE(offset + 42)`
- **ctor** `getIntLE(offset + 46)`
- **ctor** `getIntLE(offset + 50)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `getIntLE(offset + 42)`
- **ctor** `getIntLE(offset + 46)`
- **ctor** `getIntLE(offset + 50)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `getIntLE(offset + 42)`
- **ctor** `getIntLE(offset + 46)`
- **ctor** `getIntLE(offset + 50)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.id)`
- **ctor** `hashCode(this.name)`
- **ctor** `hashCode(this.markerImage)`
- **ctor** `hashCode(this.transform)`
- **ctor** `if(this.transform != null)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.name != null)`
- **ctor** `if(this.markerImage != null)`
- **ctor** `if(this.contextMenuItems != null)`
- **ctor** `if(this.contextMenuItems != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(nameOffset < 0)`
- **ctor** `if(nameLen < 0)`
- **ctor** `if(nameLen > 4096000)`
- **ctor** `if(markerImageOffset < 0)`
- **ctor** `if(markerImageLen < 0)`
- **ctor** `if(markerImageLen > 4096000)`
- **ctor** `if(contextMenuItemsOffset < 0)`
- **ctor** `if(contextMenuItemsCount < 0)`
- **ctor** `if(contextMenuItemsCount > 4096000)`
- **ctor** `if(obj instanceof MapMarker)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buf, pos3)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **method** `public MapMarker(@Nullable String id, @Nullable String name, @Nullable String markerImage, @Nullable Transform transform, @Nullable ContextMenuItem[] contextMenuItems)`
- **method** `public MapMarker()`
- **method** `public MapMarker(@Nonnull MapMarker other)`
- **method** `new MapMarker()`
- **method** `new MapMarker()`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Name", nameLen)`
- **ctor** `negativeLength("MarkerImage", markerImageLen)`
- **ctor** `negativeLength("ContextMenuItems", contextMenuItemsCount)`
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
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(nameOffsetSlot, -1)`
- **ctor** `setIntLE(markerImageOffsetSlot, -1)`
- **ctor** `setIntLE(contextMenuItemsOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringSize(this.name)`
- **ctor** `stringSize(this.markerImage)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **ctor** `stringTooLong("Name", nameLen, 4096000)`
- **ctor** `stringTooLong("MarkerImage", markerImageLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.contextMenuItems.length)`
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
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeVarString(buf, this.name, 4096000)`
- **ctor** `writeVarString(buf, this.markerImage, 4096000)`
- **ctor** `writeZero(37)`

