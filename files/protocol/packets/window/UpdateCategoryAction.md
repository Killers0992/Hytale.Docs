# protocol/packets/window/UpdateCategoryAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/window/UpdateCategoryAction.java`

## Types

### class `UpdateCategoryAction`

```java
public class UpdateCategoryAction extends WindowAction /* */
```

#### Fields

- `String category`  
  _public_
- `int categoryLen`
- `int categoryLen`
- `int categoryOffset`
- `int categoryOffsetSlot`
- `UpdateCategoryAction copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String itemCategory`  
  _public_
- `int itemCategoryLen`
- `int itemCategoryLen`
- `int itemCategoryOffset`
- `int itemCategoryOffsetSlot`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `UpdateCategoryAction obj`
- `return obj`
- `UpdateCategoryAction other`
- `int pos`
- `int pos0`
- `int pos1`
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

- **method** `UpdateCategoryAction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateCategoryAction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `error("Invalid offset for Category")`
- **ctor** `error("Offset out of bounds for Category")`
- **ctor** `error("Invalid string length for Category")`
- **ctor** `error("Category exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Category")`
- **ctor** `error("Invalid offset for ItemCategory")`
- **ctor** `error("Offset out of bounds for ItemCategory")`
- **ctor** `error("Invalid string length for ItemCategory")`
- **ctor** `error("ItemCategory exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ItemCategory")`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `hash(new Object[] { this.category, this.itemCategory })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(categoryOffset < 0)`
- **ctor** `if(categoryLen < 0)`
- **ctor** `if(categoryLen > 4096000)`
- **ctor** `if(itemCategoryOffset < 0)`
- **ctor** `if(itemCategoryLen < 0)`
- **ctor** `if(itemCategoryLen > 4096000)`
- **ctor** `if(obj instanceof UpdateCategoryAction)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Category", categoryLen)`
- **ctor** `negativeLength("ItemCategory", itemCategoryLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.category)`
- **ctor** `stringSize(this.itemCategory)`
- **ctor** `stringTooLong("Category", categoryLen, 4096000)`
- **ctor** `stringTooLong("ItemCategory", itemCategoryLen, 4096000)`
- **method** `public UpdateCategoryAction(@Nonnull String category, @Nonnull String itemCategory)`
- **method** `public UpdateCategoryAction(@Nonnull UpdateCategoryAction other)`
- **method** `new UpdateCategoryAction()`
- **method** `new UpdateCategoryAction()`
- **method** `public UpdateCategoryAction()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.category, 4096000)`
- **ctor** `writeVarString(buf, this.itemCategory, 4096000)`

