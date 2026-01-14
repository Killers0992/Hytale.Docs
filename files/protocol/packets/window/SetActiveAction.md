# protocol/packets/window/SetActiveAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/window/SetActiveAction.java`

## Types

### class `SetActiveAction`

```java
public class SetActiveAction extends WindowAction /* */
```

#### Fields

- `SetActiveAction copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SetActiveAction obj`
- `return obj`
- `SetActiveAction other`
- `int startPos`
- `boolean state`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetActiveAction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetActiveAction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SetActiveAction)`
- **ctor** `return(this.state == other.state)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetActiveAction()`
- **method** `public SetActiveAction(boolean state)`
- **method** `public SetActiveAction(@Nonnull SetActiveAction other)`
- **method** `new SetActiveAction()`
- **method** `new SetActiveAction()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.state ? 1 : 0)`
- **ctor** `writerIndex()`

