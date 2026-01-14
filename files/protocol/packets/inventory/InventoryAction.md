# protocol/packets/inventory/InventoryAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/inventory/InventoryAction.java`

## Types

### class `InventoryAction`

```java
public class InventoryAction implements Packet /* */
```

#### Fields

- `byte actionData`  
  _public_
- `InventoryAction copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `InventoryActionType inventoryActionType`  
  _public_
- `int inventorySectionId`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `InventoryAction obj`
- `return obj`
- `InventoryAction other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `InventoryAction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `InventoryAction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `getByte(offset + 5)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof InventoryAction)`
- **method** `public InventoryAction(int inventorySectionId, @Nonnull InventoryActionType inventoryActionType, byte actionData)`
- **method** `public InventoryAction(@Nonnull InventoryAction other)`
- **method** `new InventoryAction()`
- **method** `new InventoryAction()`
- **method** `public InventoryAction()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.actionData)`
- **ctor** `writeIntLE(this.inventorySectionId)`

