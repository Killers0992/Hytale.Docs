# protocol/MaterialQuantity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/MaterialQuantity.java`

## Types

### class `MaterialQuantity`

```java
public class MaterialQuantity
```

#### Fields

- `MaterialQuantity copy`
- `return copy`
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
- `int itemTag`  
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
- `MaterialQuantity obj`
- `return obj`
- `MaterialQuantity other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int quantity`  
  _public_
- `String resourceTypeId`  
  _public_
- `int resourceTypeIdLen`
- `int resourceTypeIdLen`
- `int resourceTypeIdOffset`
- `int resourceTypeIdOffsetSlot`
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

- **method** `MaterialQuantity clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `MaterialQuantity deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 17 bytes")`
- **ctor** `error("Invalid offset for ItemId")`
- **ctor** `error("Offset out of bounds for ItemId")`
- **ctor** `error("Invalid string length for ItemId")`
- **ctor** `error("ItemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ItemId")`
- **ctor** `error("Invalid offset for ResourceTypeId")`
- **ctor** `error("Offset out of bounds for ResourceTypeId")`
- **ctor** `error("Invalid string length for ResourceTypeId")`
- **ctor** `error("ResourceTypeId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ResourceTypeId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.itemId != null)`
- **ctor** `if(this.resourceTypeId != null)`
- **ctor** `if(itemIdOffset < 0)`
- **ctor** `if(itemIdLen < 0)`
- **ctor** `if(itemIdLen > 4096000)`
- **ctor** `if(resourceTypeIdOffset < 0)`
- **ctor** `if(resourceTypeIdLen < 0)`
- **ctor** `if(resourceTypeIdLen > 4096000)`
- **ctor** `if(obj instanceof MaterialQuantity)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **method** `public MaterialQuantity()`
- **method** `public MaterialQuantity(@Nullable String itemId, int itemTag, @Nullable String resourceTypeId, int quantity)`
- **method** `public MaterialQuantity(@Nonnull MaterialQuantity other)`
- **method** `new MaterialQuantity()`
- **method** `new MaterialQuantity()`
- **ctor** `negativeLength("ItemId", itemIdLen)`
- **ctor** `negativeLength("ResourceTypeId", resourceTypeIdLen)`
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
- **ctor** `setIntLE(resourceTypeIdOffsetSlot, -1)`
- **ctor** `stringSize(this.itemId)`
- **ctor** `stringSize(this.resourceTypeId)`
- **ctor** `stringTooLong("ItemId", itemIdLen, 4096000)`
- **ctor** `stringTooLong("ResourceTypeId", resourceTypeIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.itemTag)`
- **ctor** `writeIntLE(this.quantity)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.itemId, 4096000)`
- **ctor** `writeVarString(buf, this.resourceTypeId, 4096000)`

