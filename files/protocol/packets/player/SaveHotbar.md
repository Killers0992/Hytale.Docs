# protocol/packets/player/SaveHotbar.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/SaveHotbar.java`

## Types

### class `SaveHotbar`

```java
public class SaveHotbar implements Packet /* */
```

#### Fields

- `SaveHotbar copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `byte inventoryRow`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SaveHotbar obj`
- `return obj`
- `SaveHotbar other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SaveHotbar clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SaveHotbar deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `getByte(offset + 0)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SaveHotbar)`
- **ctor** `return(this.inventoryRow == other.inventoryRow)`
- **method** `public SaveHotbar()`
- **method** `public SaveHotbar(byte inventoryRow)`
- **method** `public SaveHotbar(@Nonnull SaveHotbar other)`
- **method** `new SaveHotbar()`
- **method** `new SaveHotbar()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.inventoryRow)`

