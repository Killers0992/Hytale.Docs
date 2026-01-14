# protocol/ItemCategory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemCategory.java`

## Types

### class `ItemCategory`

```java
public class ItemCategory
```

#### Fields

- `int arrLen`
- `< arrLen`
- `ItemCategory[] children`  
  _public_
- `int childrenCount`
- `< childrenCount`
- `int childrenCount`
- `< childrenCount`
- `int childrenOffset`
- `int childrenOffsetSlot`
- `int childrenSize`
- `ItemCategory copy`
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
- `String icon`  
  _public_
- `int iconLen`
- `int iconLen`
- `int iconOffset`
- `int iconOffsetSlot`
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `ItemGridInfoDisplayMode infoDisplayMode`  
  _public_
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
- `ItemCategory obj`
- `return obj`
- `int order`  
  _public_
- `ItemCategory other`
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

- **ctor** `arrayTooLong("Children", childrenCount, 4096000)`
- **ctor** `arrayTooLong("Children", this.children.length, 4096000)`
- **method** `ItemCategory clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos3)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `ItemCategory deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 22 bytes")`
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
- **ctor** `error("Invalid offset for Icon")`
- **ctor** `error("Offset out of bounds for Icon")`
- **ctor** `error("Invalid string length for Icon")`
- **ctor** `error("Icon exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Icon")`
- **ctor** `error("Invalid offset for Children")`
- **ctor** `error("Offset out of bounds for Children")`
- **ctor** `error("Invalid array count for Children")`
- **ctor** `error("Children exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < childrenCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < childrenCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.id)`
- **ctor** `hashCode(this.name)`
- **ctor** `hashCode(this.icon)`
- **ctor** `hashCode(this.order)`
- **ctor** `hashCode(this.infoDisplayMode)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.name != null)`
- **ctor** `if(this.icon != null)`
- **ctor** `if(this.children != null)`
- **ctor** `if(this.children != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(nameOffset < 0)`
- **ctor** `if(nameLen < 0)`
- **ctor** `if(nameLen > 4096000)`
- **ctor** `if(iconOffset < 0)`
- **ctor** `if(iconLen < 0)`
- **ctor** `if(iconLen > 4096000)`
- **ctor** `if(childrenOffset < 0)`
- **ctor** `if(childrenCount < 0)`
- **ctor** `if(childrenCount > 4096000)`
- **ctor** `if(obj instanceof ItemCategory)`
- **method** `public ItemCategory(@Nullable String id, @Nullable String name, @Nullable String icon, int order, @Nonnull ItemGridInfoDisplayMode infoDisplayMode, @Nullable ItemCategory[] children)`
- **method** `public ItemCategory(@Nonnull ItemCategory other)`
- **method** `new ItemCategory()`
- **method** `new ItemCategory()`
- **method** `public ItemCategory()`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buf, pos3)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Name", nameLen)`
- **ctor** `negativeLength("Icon", iconLen)`
- **ctor** `negativeLength("Children", childrenCount)`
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
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(nameOffsetSlot, -1)`
- **ctor** `setIntLE(iconOffsetSlot, -1)`
- **ctor** `setIntLE(childrenOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringSize(this.name)`
- **ctor** `stringSize(this.icon)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **ctor** `stringTooLong("Name", nameLen, 4096000)`
- **ctor** `stringTooLong("Icon", iconLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.children.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.order)`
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
- **ctor** `writeVarString(buf, this.icon, 4096000)`

