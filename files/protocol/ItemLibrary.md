# protocol/ItemLibrary.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemLibrary.java`

## Types

### class `ItemLibrary`

```java
public class ItemLibrary
```

#### Fields

- `Map[] arrayOfMap`
- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `String>[] blockMap`
- `int blockMapCount`
- `< blockMapCount`
- `int blockMapCount`
- `< blockMapCount`
- `int blockMapDictLen`
- `< blockMapDictLen`
- `int blockMapOffset`
- `int blockMapOffsetSlot`
- `int blockMapSize`
- `int blockMapValLen`
- `ItemLibrary copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int elemPos`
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
- `ItemBase[] items`  
  _public_
- `int itemsCount`
- `< itemsCount`
- `int itemsCount`
- `< itemsCount`
- `int itemsOffset`
- `int itemsOffsetSlot`
- `int itemsSize`
- `int j`
- `int j`
- `int key`
- `String> map`
- `int mapLen`
- `< mapLen`
- `int mapPos`
- `int mapVarLen`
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
- `ItemLibrary obj`
- `return obj`
- `ItemLibrary other`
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
- `ValidationResult structResult`
- `return true`
- `String val`
- `int valLen`
- `int valVarLen`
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

- **ctor** `arrayTooLong("Items", itemsCount, 4096000)`
- **ctor** `arrayTooLong("BlockMap", blockMapCount, 4096000)`
- **ctor** `arrayTooLong("Items", this.items.length, 4096000)`
- **ctor** `arrayTooLong("BlockMap", this.blockMap.length, 4096000)`
- **method** `ItemLibrary clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `ItemLibrary deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for Items")`
- **ctor** `error("Offset out of bounds for Items")`
- **ctor** `error("Invalid array count for Items")`
- **ctor** `error("Items exceeds max length 4096000")`
- **ctor** `error("Invalid offset for BlockMap")`
- **ctor** `error("Offset out of bounds for BlockMap")`
- **ctor** `error("Invalid array count for BlockMap")`
- **ctor** `error("BlockMap exceeds max length 4096000")`
- **ctor** `error("Invalid dictionary count in BlockMap[" + i + "]")`
- **ctor** `error("Buffer overflow reading blockMapKey")`
- **ctor** `error("Invalid string length for blockMapVal")`
- **ctor** `error("blockMapVal exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading blockMapVal")`
- **ctor** `for(int i = 0; i < itemsCount; i++)`
- **ctor** `for(int i = 0; i < blockMapCount; i++)`
- **ctor** `for(int j = 0; j < mapLen; j++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(Map<Integer, String> item : this.blockMap)`
- **ctor** `for(int i = 0; i < itemsCount; i++)`
- **ctor** `for(int i = 0; i < blockMapCount; i++)`
- **ctor** `for(int j = 0; j < blockMapDictLen; j++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(mapPos)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.items != null)`
- **ctor** `if(this.items != null)`
- **ctor** `if(this.blockMap != null)`
- **ctor** `if(itemsOffset < 0)`
- **ctor** `if(itemsCount < 0)`
- **ctor** `if(itemsCount > 4096000)`
- **ctor** `if(blockMapOffset < 0)`
- **ctor** `if(blockMapCount < 0)`
- **ctor** `if(blockMapCount > 4096000)`
- **ctor** `if(blockMapDictLen < 0)`
- **ctor** `if(blockMapValLen < 0)`
- **ctor** `if(blockMapValLen > 4096000)`
- **ctor** `if(obj instanceof ItemLibrary)`
- **method** `public ItemLibrary()`
- **method** `public ItemLibrary(@Nullable ItemBase[] items, @Nullable Map<Integer, String>[] blockMap)`
- **method** `public ItemLibrary(@Nonnull ItemLibrary other)`
- **method** `new ItemLibrary()`
- **method** `new ItemLibrary()`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, mapPos)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Items", itemsCount)`
- **ctor** `negativeLength("BlockMap", blockMapCount)`
- **ctor** `negativeLength("val", valLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, mapPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, mapPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(itemsOffsetSlot, -1)`
- **ctor** `setIntLE(blockMapOffsetSlot, -1)`
- **ctor** `stringTooLong("val", valLen, 4096000)`
- **ctor** `sum()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.items.length)`
- **ctor** `write(buf, this.blockMap.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

