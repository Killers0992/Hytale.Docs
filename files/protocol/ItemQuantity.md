# protocol/ItemQuantity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemQuantity.java`

## Types

### class `ItemQuantity`

```java
public class ItemQuantity
```

#### Fields

- `ItemQuantity copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String itemId`  
  _public_
- `int itemIdLen`
- `int itemIdLen`
- `int itemIdVarLen`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ItemQuantity obj`
- `return obj`
- `ItemQuantity other`
- `int pos`
- `int pos`
- `int pos`
- `int quantity`  
  _public_
- `int size`
- `return size`
- `int sl`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ItemQuantity clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ItemQuantity deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid string length for ItemId")`
- **ctor** `error("ItemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ItemId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(itemIdLen < 0)`
- **ctor** `if(itemIdLen > 4096000)`
- **ctor** `if(obj instanceof ItemQuantity)`
- **method** `public ItemQuantity()`
- **method** `public ItemQuantity(@Nullable String itemId, int quantity)`
- **method** `public ItemQuantity(@Nonnull ItemQuantity other)`
- **method** `new ItemQuantity()`
- **method** `new ItemQuantity()`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ItemId", itemIdLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.itemId)`
- **ctor** `stringTooLong("ItemId", itemIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.quantity)`
- **ctor** `writeVarString(buf, this.itemId, 4096000)`

