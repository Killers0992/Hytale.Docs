# protocol/InventorySection.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/InventorySection.java`

## Types

### class `InventorySection`

```java
public class InventorySection
```

#### Fields

- `short capacity`  
  _public_
- `InventorySection copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `ItemWithAllMetadata> items`
- `int itemsCount`
- `< itemsCount`
- `int itemsCount`
- `< itemsCount`
- `int itemsSize`
- `int key`
- `ItemWithAllMetadata> m`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `InventorySection obj`
- `return obj`
- `InventorySection other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `ItemWithAllMetadata val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `InventorySection clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `InventorySection deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("Items", itemsCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 3 bytes")`
- **ctor** `error("Invalid dictionary count for Items")`
- **ctor** `error("Items exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < itemsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < itemsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(pos)`
- **ctor** `getShortLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.items != null)`
- **ctor** `if(this.items != null)`
- **ctor** `if(itemsCount < 0)`
- **ctor** `if(itemsCount > 4096000)`
- **ctor** `if(this.items != null)`
- **ctor** `if(obj instanceof InventorySection)`
- **method** `public InventorySection()`
- **method** `public InventorySection(@Nullable Map<Integer, ItemWithAllMetadata> items, short capacity)`
- **method** `public InventorySection(@Nonnull InventorySection other)`
- **method** `new InventorySection()`
- **method** `new InventorySection()`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Items", itemsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(itemsCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeShortLE(this.capacity)`

