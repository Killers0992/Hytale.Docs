# protocol/packets/assets/UpdateFieldcraftCategories.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateFieldcraftCategories.java`

## Types

### class `UpdateFieldcraftCategories`

```java
public class UpdateFieldcraftCategories implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `UpdateFieldcraftCategories copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `ItemCategory[] itemCategories`  
  _public_
- `int itemCategoriesCount`
- `< itemCategoriesCount`
- `int itemCategoriesCount`
- `< itemCategoriesCount`
- `int itemCategoriesSize`
- `int itemCategoriesVarLen`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateFieldcraftCategories obj`
- `return obj`
- `UpdateFieldcraftCategories other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `ValidationResult structResult`
- `return true`
- `UpdateType type`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("ItemCategories", itemCategoriesCount, 4096000)`
- **ctor** `arrayTooLong("ItemCategories", this.itemCategories.length, 4096000)`
- **method** `UpdateFieldcraftCategories clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateFieldcraftCategories deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid array count for ItemCategories")`
- **ctor** `error("ItemCategories exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < itemCategoriesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < itemCategoriesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.type)`
- **ctor** `if(this.itemCategories != null)`
- **ctor** `if(this.itemCategories != null)`
- **ctor** `if(itemCategoriesCount < 0)`
- **ctor** `if(itemCategoriesCount > 4096000)`
- **ctor** `if(obj instanceof UpdateFieldcraftCategories)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ItemCategories", itemCategoriesCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(itemCategoriesCount)`
- **method** `public UpdateFieldcraftCategories(@Nonnull UpdateType type, @Nullable ItemCategory[] itemCategories)`
- **method** `public UpdateFieldcraftCategories(@Nonnull UpdateFieldcraftCategories other)`
- **method** `new UpdateFieldcraftCategories()`
- **method** `new UpdateFieldcraftCategories()`
- **method** `public UpdateFieldcraftCategories()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.itemCategories.length)`
- **ctor** `writeByte(nullBits)`

