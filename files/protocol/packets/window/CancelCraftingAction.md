# protocol/packets/window/CancelCraftingAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/window/CancelCraftingAction.java`

## Types

### class `CancelCraftingAction`

```java
public class CancelCraftingAction extends WindowAction /* */
```

#### Fields

- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `CancelCraftingAction obj`
- `return obj`
- `CancelCraftingAction other`
- `int startPos`
- `return true`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `new CancelCraftingAction()`
- **method** `new CancelCraftingAction()`
- **method** `CancelCraftingAction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `CancelCraftingAction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 0 bytes")`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof CancelCraftingAction)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writerIndex()`

