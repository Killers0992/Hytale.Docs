# protocol/packets/window/OpenWindow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/window/OpenWindow.java`

## Types

### class `OpenWindow`

```java
public class OpenWindow implements Packet
```

#### Fields

- `OpenWindow copy`
- `return copy`
- `ExtraResources extraResources`  
  _public_
- `int extraResourcesOffset`
- `int extraResourcesOffsetSlot`
- `ValidationResult extraResourcesResult`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int id`  
  _public_
- `InventorySection inventory`  
  _public_
- `int inventoryOffset`
- `int inventoryOffsetSlot`
- `ValidationResult inventoryResult`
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
- `OpenWindow obj`
- `return obj`
- `OpenWindow other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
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
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `String windowData`  
  _public_
- `int windowDataLen`
- `int windowDataLen`
- `int windowDataOffset`
- `int windowDataOffsetSlot`
- `WindowType windowType`  
  _public_

#### Methods / Constructors

- **method** `OpenWindow clone()`  
  _public_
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
- **method** `OpenWindow deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos1)`
- **ctor** `deserialize(buf, varPos2)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 18 bytes")`
- **ctor** `error("Invalid offset for WindowData")`
- **ctor** `error("Offset out of bounds for WindowData")`
- **ctor** `error("Invalid string length for WindowData")`
- **ctor** `error("WindowData exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading WindowData")`
- **ctor** `error("Invalid offset for Inventory")`
- **ctor** `error("Offset out of bounds for Inventory")`
- **ctor** `error("Invalid offset for ExtraResources")`
- **ctor** `error("Offset out of bounds for ExtraResources")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.windowData != null)`
- **ctor** `if(this.inventory != null)`
- **ctor** `if(this.extraResources != null)`
- **ctor** `if(windowDataOffset < 0)`
- **ctor** `if(windowDataLen < 0)`
- **ctor** `if(windowDataLen > 4096000)`
- **ctor** `if(inventoryOffset < 0)`
- **ctor** `if(extraResourcesOffset < 0)`
- **ctor** `if(obj instanceof OpenWindow)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("WindowData", windowDataLen)`
- **method** `public OpenWindow(int id, @Nonnull WindowType windowType, @Nullable String windowData, @Nullable InventorySection inventory, @Nullable ExtraResources extraResources)`
- **method** `public OpenWindow(@Nonnull OpenWindow other)`
- **method** `new OpenWindow()`
- **method** `new OpenWindow()`
- **method** `public OpenWindow()`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(windowDataOffsetSlot, -1)`
- **ctor** `setIntLE(inventoryOffsetSlot, -1)`
- **ctor** `setIntLE(extraResourcesOffsetSlot, -1)`
- **ctor** `stringSize(this.windowData)`
- **ctor** `stringTooLong("WindowData", windowDataLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.id)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.windowData, 4096000)`

