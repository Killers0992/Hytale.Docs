# protocol/packets/window/ChangeBlockAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/window/ChangeBlockAction.java`

## Types

### class `ChangeBlockAction`

```java
public class ChangeBlockAction extends WindowAction /* */
```

#### Fields

- `ChangeBlockAction copy`
- `return copy`
- `boolean down`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `ChangeBlockAction obj`
- `return obj`
- `ChangeBlockAction other`
- `int startPos`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public ChangeBlockAction()`
- **method** `public ChangeBlockAction(boolean down)`
- **method** `public ChangeBlockAction(@Nonnull ChangeBlockAction other)`
- **method** `new ChangeBlockAction()`
- **method** `new ChangeBlockAction()`
- **method** `ChangeBlockAction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ChangeBlockAction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ChangeBlockAction)`
- **ctor** `return(this.down == other.down)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.down ? 1 : 0)`
- **ctor** `writerIndex()`

