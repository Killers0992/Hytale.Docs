# protocol/packets/inventory/MoveItemStack.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/inventory/MoveItemStack.java`

## Types

### class `MoveItemStack`

```java
public class MoveItemStack implements Packet
```

#### Fields

- `MoveItemStack copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int fromSectionId`  
  _public_
- `int fromSlotId`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `MoveItemStack obj`
- `return obj`
- `MoveItemStack other`
- `int PACKET_ID`  
  _final_
- `int quantity`  
  _public_
- `int toSectionId`  
  _public_
- `int toSlotId`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `MoveItemStack clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `MoveItemStack deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 20 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 16)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof MoveItemStack)`
- **method** `public MoveItemStack()`
- **method** `public MoveItemStack(int fromSectionId, int fromSlotId, int quantity, int toSectionId, int toSlotId)`
- **method** `public MoveItemStack(@Nonnull MoveItemStack other)`
- **method** `new MoveItemStack()`
- **method** `new MoveItemStack()`
- **ctor** `return(this.fromSectionId == other.fromSectionId && this.fromSlotId == other.fromSlotId && this.quantity == other.quantity && this.toSectionId == other.toSectionId && this.toSlotId == other.toSlotId)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.fromSectionId)`
- **ctor** `writeIntLE(this.fromSlotId)`
- **ctor** `writeIntLE(this.quantity)`
- **ctor** `writeIntLE(this.toSectionId)`
- **ctor** `writeIntLE(this.toSlotId)`

