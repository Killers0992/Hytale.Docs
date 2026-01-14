# protocol/packets/inventory/DropItemStack.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/inventory/DropItemStack.java`

## Types

### class `DropItemStack`

```java
public class DropItemStack implements Packet /* */
```

#### Fields

- `DropItemStack copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int inventorySectionId`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `DropItemStack obj`
- `return obj`
- `DropItemStack other`
- `int PACKET_ID`  
  _final_
- `int quantity`  
  _public_
- `int slotId`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `DropItemStack clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `DropItemStack deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `public DropItemStack()`
- **method** `public DropItemStack(int inventorySectionId, int slotId, int quantity)`
- **method** `public DropItemStack(@Nonnull DropItemStack other)`
- **method** `new DropItemStack()`
- **method** `new DropItemStack()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 12 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof DropItemStack)`
- **ctor** `return(this.inventorySectionId == other.inventorySectionId && this.slotId == other.slotId && this.quantity == other.quantity)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.inventorySectionId)`
- **ctor** `writeIntLE(this.slotId)`
- **ctor** `writeIntLE(this.quantity)`

