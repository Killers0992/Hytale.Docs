# protocol/ItemWithAllMetadata.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemWithAllMetadata.java`

## Types

### class `ItemWithAllMetadata`

```java
public class ItemWithAllMetadata
```

#### Fields

- `ItemWithAllMetadata copy`
- `return copy`
- `double durability`  
  _public_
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
- `double maxDurability`  
  _public_
- `int maxEnd`
- `return maxEnd`
- `String metadata`  
  _public_
- `int metadataLen`
- `int metadataLen`
- `int metadataOffset`
- `int metadataOffsetSlot`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ItemWithAllMetadata obj`
- `return obj`
- `ItemWithAllMetadata other`
- `boolean overrideDroppedItemAnimation`  
  _public_
- `int pos`
- `int pos0`
- `int pos1`
- `int quantity`  
  _public_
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

#### Methods / Constructors

- **method** `ItemWithAllMetadata clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ItemWithAllMetadata deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 30 bytes")`
- **ctor** `error("Invalid offset for ItemId")`
- **ctor** `error("Offset out of bounds for ItemId")`
- **ctor** `error("Invalid string length for ItemId")`
- **ctor** `error("ItemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ItemId")`
- **ctor** `error("Invalid offset for Metadata")`
- **ctor** `error("Offset out of bounds for Metadata")`
- **ctor** `error("Invalid string length for Metadata")`
- **ctor** `error("Metadata exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Metadata")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getDoubleLE(offset + 5)`
- **ctor** `getDoubleLE(offset + 13)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.metadata != null)`
- **ctor** `if(itemIdOffset < 0)`
- **ctor** `if(itemIdLen < 0)`
- **ctor** `if(itemIdLen > 4096000)`
- **ctor** `if(metadataOffset < 0)`
- **ctor** `if(metadataLen < 0)`
- **ctor** `if(metadataLen > 4096000)`
- **ctor** `if(obj instanceof ItemWithAllMetadata)`
- **method** `public ItemWithAllMetadata(@Nonnull String itemId, int quantity, double durability, double maxDurability, boolean overrideDroppedItemAnimation, @Nullable String metadata)`
- **method** `public ItemWithAllMetadata(@Nonnull ItemWithAllMetadata other)`
- **method** `new ItemWithAllMetadata()`
- **method** `new ItemWithAllMetadata()`
- **method** `public ItemWithAllMetadata()`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ItemId", itemIdLen)`
- **ctor** `negativeLength("Metadata", metadataLen)`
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
- **ctor** `setIntLE(metadataOffsetSlot, -1)`
- **ctor** `stringSize(this.itemId)`
- **ctor** `stringSize(this.metadata)`
- **ctor** `stringTooLong("ItemId", itemIdLen, 4096000)`
- **ctor** `stringTooLong("Metadata", metadataLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.overrideDroppedItemAnimation ? 1 : 0)`
- **ctor** `writeDoubleLE(this.durability)`
- **ctor** `writeDoubleLE(this.maxDurability)`
- **ctor** `writeIntLE(this.quantity)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.itemId, 4096000)`
- **ctor** `writeVarString(buf, this.metadata, 4096000)`

