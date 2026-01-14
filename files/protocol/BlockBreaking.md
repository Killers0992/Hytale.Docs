# protocol/BlockBreaking.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BlockBreaking.java`

## Types

### class `BlockBreaking`

```java
public class BlockBreaking
```

#### Fields

- `BlockBreaking copy`
- `return copy`
- `String dropListId`  
  _public_
- `int dropListIdLen`
- `int dropListIdLen`
- `int dropListIdOffset`
- `int dropListIdOffsetSlot`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String gatherType`  
  _public_
- `int gatherTypeLen`
- `int gatherTypeLen`
- `int gatherTypeOffset`
- `int gatherTypeOffsetSlot`
- `float health`  
  _public_
- `String itemId`  
  _public_
- `int itemIdLen`
- `int itemIdLen`
- `int itemIdOffset`
- `int itemIdOffsetSlot`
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
- `BlockBreaking obj`
- `return obj`
- `BlockBreaking other`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int quality`  
  _public_
- `int quantity`  
  _public_
- `int size`
- `return size`
- `int sl`
- `int sl`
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

#### Methods / Constructors

- **method** `public BlockBreaking(@Nullable String gatherType, float health, int quantity, int quality, @Nullable String itemId, @Nullable String dropListId)`
- **method** `public BlockBreaking(@Nonnull BlockBreaking other)`
- **method** `new BlockBreaking()`
- **method** `new BlockBreaking()`
- **method** `public BlockBreaking()`
- **method** `BlockBreaking clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BlockBreaking deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 25 bytes")`
- **ctor** `error("Invalid offset for GatherType")`
- **ctor** `error("Offset out of bounds for GatherType")`
- **ctor** `error("Invalid string length for GatherType")`
- **ctor** `error("GatherType exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading GatherType")`
- **ctor** `error("Invalid offset for ItemId")`
- **ctor** `error("Offset out of bounds for ItemId")`
- **ctor** `error("Invalid string length for ItemId")`
- **ctor** `error("ItemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ItemId")`
- **ctor** `error("Invalid offset for DropListId")`
- **ctor** `error("Offset out of bounds for DropListId")`
- **ctor** `error("Invalid string length for DropListId")`
- **ctor** `error("DropListId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading DropListId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.gatherType != null)`
- **ctor** `if(this.itemId != null)`
- **ctor** `if(this.dropListId != null)`
- **ctor** `if(gatherTypeOffset < 0)`
- **ctor** `if(gatherTypeLen < 0)`
- **ctor** `if(gatherTypeLen > 4096000)`
- **ctor** `if(itemIdOffset < 0)`
- **ctor** `if(itemIdLen < 0)`
- **ctor** `if(itemIdLen > 4096000)`
- **ctor** `if(dropListIdOffset < 0)`
- **ctor** `if(dropListIdLen < 0)`
- **ctor** `if(dropListIdLen > 4096000)`
- **ctor** `if(obj instanceof BlockBreaking)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("GatherType", gatherTypeLen)`
- **ctor** `negativeLength("ItemId", itemIdLen)`
- **ctor** `negativeLength("DropListId", dropListIdLen)`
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
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(gatherTypeOffsetSlot, -1)`
- **ctor** `setIntLE(itemIdOffsetSlot, -1)`
- **ctor** `setIntLE(dropListIdOffsetSlot, -1)`
- **ctor** `stringSize(this.gatherType)`
- **ctor** `stringSize(this.itemId)`
- **ctor** `stringSize(this.dropListId)`
- **ctor** `stringTooLong("GatherType", gatherTypeLen, 4096000)`
- **ctor** `stringTooLong("ItemId", itemIdLen, 4096000)`
- **ctor** `stringTooLong("DropListId", dropListIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.health)`
- **ctor** `writeIntLE(this.quantity)`
- **ctor** `writeIntLE(this.quality)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.gatherType, 4096000)`
- **ctor** `writeVarString(buf, this.itemId, 4096000)`
- **ctor** `writeVarString(buf, this.dropListId, 4096000)`

