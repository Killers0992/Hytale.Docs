# protocol/packets/assets/UpdateItems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateItems.java`

## Types

### class `UpdateItems`

```java
public class UpdateItems implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `UpdateItems copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `ItemBase> items`
- `int itemsCount`
- `< itemsCount`
- `int itemsCount`
- `< itemsCount`
- `int itemsOffset`
- `int itemsOffsetSlot`
- `int itemsSize`
- `String key`
- `int keyLen`
- `int keyLen`
- `int keyVarLen`
- `ItemBase> m`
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
- `UpdateItems obj`
- `return obj`
- `UpdateItems other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `String[] removedItems`  
  _public_
- `int removedItemsCount`
- `< removedItemsCount`
- `int removedItemsCount`
- `< removedItemsCount`
- `int removedItemsOffset`
- `int removedItemsOffsetSlot`
- `int removedItemsSize`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `int strLen`
- `int strLen`
- `int strVarLen`
- `return true`
- `UpdateType type`  
  _public_
- `boolean updateIcons`  
  _public_
- `boolean updateModels`  
  _public_
- `ItemBase val`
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

- **ctor** `arrayTooLong("RemovedItems", removedItemsCount, 4096000)`
- **ctor** `arrayTooLong("RemovedItems", this.removedItems.length, 4096000)`
- **method** `UpdateItems clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateItems deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("Items", itemsCount, 4096000)`
- **ctor** `duplicateKey("items", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 12 bytes")`
- **ctor** `error("Invalid offset for Items")`
- **ctor** `error("Offset out of bounds for Items")`
- **ctor** `error("Invalid dictionary count for Items")`
- **ctor** `error("Items exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Invalid offset for RemovedItems")`
- **ctor** `error("Offset out of bounds for RemovedItems")`
- **ctor** `error("Invalid array count for RemovedItems")`
- **ctor** `error("RemovedItems exceeds max length 4096000")`
- **ctor** `error("Invalid string length in RemovedItems")`
- **ctor** `error("Buffer overflow reading string in RemovedItems")`
- **ctor** `for(int i = 0; i < itemsCount; i++)`
- **ctor** `for(int i = 0; i < removedItemsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < itemsCount; i++)`
- **ctor** `for(int i = 0; i < removedItemsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.type)`
- **ctor** `hashCode(this.items)`
- **ctor** `hashCode(this.updateModels)`
- **ctor** `hashCode(this.updateIcons)`
- **ctor** `if(this.removedItems != null)`
- **ctor** `if(this.items != null)`
- **ctor** `if(this.removedItems != null)`
- **ctor** `if(itemsOffset < 0)`
- **ctor** `if(itemsCount < 0)`
- **ctor** `if(itemsCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(removedItemsOffset < 0)`
- **ctor** `if(removedItemsCount < 0)`
- **ctor** `if(removedItemsCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(this.items != null)`
- **ctor** `if(obj instanceof UpdateItems)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, dictPos)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Items", itemsCount)`
- **ctor** `negativeLength("key", keyLen)`
- **ctor** `negativeLength("RemovedItems", removedItemsCount)`
- **ctor** `negativeLength("removedItems[" + i + "]", strLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, dictPos)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, dictPos)`
- **ctor** `readVarString(buf, elemPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(itemsOffsetSlot, -1)`
- **ctor** `setIntLE(removedItemsOffsetSlot, -1)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **ctor** `stringTooLong("removedItems[" + i + "]", strLen, 4096000)`
- **method** `public UpdateItems(@Nonnull UpdateType type, @Nullable Map<String, ItemBase> items, @Nullable String[] removedItems, boolean updateModels, boolean updateIcons)`
- **method** `public UpdateItems(@Nonnull UpdateItems other)`
- **method** `new UpdateItems()`
- **method** `new UpdateItems()`
- **method** `public UpdateItems()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.removedItems.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.updateModels ? 1 : 0)`
- **ctor** `writeByte(this.updateIcons ? 1 : 0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, item, 4096000)`

