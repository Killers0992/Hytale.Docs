# protocol/packets/interface_/ResetUserInterfaceState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/ResetUserInterfaceState.java`

## Types

### class `ResetUserInterfaceState`

```java
public class ResetUserInterfaceState implements Packet /* */
```

#### Fields

- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `ResetUserInterfaceState obj`
- `return obj`
- `ResetUserInterfaceState other`
- `int PACKET_ID`  
  _final_
- `return true`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ResetUserInterfaceState clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ResetUserInterfaceState deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 0 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ResetUserInterfaceState)`
- **method** `new ResetUserInterfaceState()`
- **method** `new ResetUserInterfaceState()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_

