# protocol/packets/inventory/SmartMoveItemStack.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/inventory/SmartMoveItemStack.java`

## Types

### class `SmartMoveItemStack`

```java
public class SmartMoveItemStack implements Packet /* */
```

#### Fields

- `SmartMoveItemStack copy`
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
- `SmartMoveType moveType`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SmartMoveItemStack obj`
- `return obj`
- `SmartMoveItemStack other`
- `int PACKET_ID`  
  _final_
- `int quantity`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SmartMoveItemStack clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SmartMoveItemStack deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SmartMoveItemStack)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SmartMoveItemStack(int fromSectionId, int fromSlotId, int quantity, @Nonnull SmartMoveType moveType)`
- **method** `public SmartMoveItemStack(@Nonnull SmartMoveItemStack other)`
- **method** `new SmartMoveItemStack()`
- **method** `new SmartMoveItemStack()`
- **method** `public SmartMoveItemStack()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.fromSectionId)`
- **ctor** `writeIntLE(this.fromSlotId)`
- **ctor** `writeIntLE(this.quantity)`

