# protocol/packets/inventory/SetCreativeItem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/inventory/SetCreativeItem.java`

## Types

### class `SetCreativeItem`

```java
public class SetCreativeItem implements Packet /* */
```

#### Fields

- `SetCreativeItem copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int inventorySectionId`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `ItemQuantity item`  
  _public_
- `ValidationResult itemResult`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SetCreativeItem obj`
- `return obj`
- `SetCreativeItem other`
- `boolean override`  
  _public_
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int slotId`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetCreativeItem clone()`  
  _public_
- **ctor** `clone()`
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `SetCreativeItem deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SetCreativeItem)`
- **method** `new ItemQuantity()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `public SetCreativeItem(int inventorySectionId, int slotId, @Nonnull ItemQuantity item, boolean override)`
- **method** `public SetCreativeItem(@Nonnull SetCreativeItem other)`
- **method** `new SetCreativeItem()`
- **method** `new SetCreativeItem()`
- **method** `public SetCreativeItem()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(this.override ? 1 : 0)`
- **ctor** `writeIntLE(this.inventorySectionId)`
- **ctor** `writeIntLE(this.slotId)`

