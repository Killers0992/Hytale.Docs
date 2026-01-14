# protocol/Harvesting.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Harvesting.java`

## Types

### class `Harvesting`

```java
public class Harvesting
```

#### Fields

- `Harvesting copy`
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
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `Harvesting obj`
- `return obj`
- `Harvesting other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int size`
- `return size`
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

#### Methods / Constructors

- **method** `Harvesting clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Harvesting deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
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
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `public Harvesting()`
- **method** `public Harvesting(@Nullable String itemId, @Nullable String dropListId)`
- **method** `public Harvesting(@Nonnull Harvesting other)`
- **method** `new Harvesting()`
- **method** `new Harvesting()`
- **ctor** `hash(new Object[] { this.itemId, this.dropListId })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.itemId != null)`
- **ctor** `if(this.dropListId != null)`
- **ctor** `if(itemIdOffset < 0)`
- **ctor** `if(itemIdLen < 0)`
- **ctor** `if(itemIdLen > 4096000)`
- **ctor** `if(dropListIdOffset < 0)`
- **ctor** `if(dropListIdLen < 0)`
- **ctor** `if(dropListIdLen > 4096000)`
- **ctor** `if(obj instanceof Harvesting)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ItemId", itemIdLen)`
- **ctor** `negativeLength("DropListId", dropListIdLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(itemIdOffsetSlot, -1)`
- **ctor** `setIntLE(dropListIdOffsetSlot, -1)`
- **ctor** `stringSize(this.itemId)`
- **ctor** `stringSize(this.dropListId)`
- **ctor** `stringTooLong("ItemId", itemIdLen, 4096000)`
- **ctor** `stringTooLong("DropListId", dropListIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.itemId, 4096000)`
- **ctor** `writeVarString(buf, this.dropListId, 4096000)`

