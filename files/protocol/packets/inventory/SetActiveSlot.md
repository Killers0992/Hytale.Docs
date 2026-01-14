# protocol/packets/inventory/SetActiveSlot.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/inventory/SetActiveSlot.java`

## Types

### class `SetActiveSlot`

```java
public class SetActiveSlot implements Packet /* */
```

#### Fields

- `int activeSlot`  
  _public_
- `SetActiveSlot copy`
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
- `SetActiveSlot obj`
- `return obj`
- `SetActiveSlot other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetActiveSlot clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetActiveSlot deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SetActiveSlot)`
- **ctor** `return(this.inventorySectionId == other.inventorySectionId && this.activeSlot == other.activeSlot)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetActiveSlot()`
- **method** `public SetActiveSlot(int inventorySectionId, int activeSlot)`
- **method** `public SetActiveSlot(@Nonnull SetActiveSlot other)`
- **method** `new SetActiveSlot()`
- **method** `new SetActiveSlot()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.inventorySectionId)`
- **ctor** `writeIntLE(this.activeSlot)`

