# protocol/packets/window/CloseWindow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/window/CloseWindow.java`

## Types

### class `CloseWindow`

```java
public class CloseWindow implements Packet /* */
```

#### Fields

- `CloseWindow copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int id`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `CloseWindow obj`
- `return obj`
- `CloseWindow other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `CloseWindow clone()`  
  _public_
- **method** `public CloseWindow()`
- **method** `public CloseWindow(int id)`
- **method** `public CloseWindow(@Nonnull CloseWindow other)`
- **method** `new CloseWindow()`
- **method** `new CloseWindow()`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `CloseWindow deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof CloseWindow)`
- **ctor** `return(this.id == other.id)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.id)`

