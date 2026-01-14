# protocol/packets/world/ServerSetPaused.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/ServerSetPaused.java`

## Types

### class `ServerSetPaused`

```java
public class ServerSetPaused implements Packet /* */
```

#### Fields

- `ServerSetPaused copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `ServerSetPaused obj`
- `return obj`
- `ServerSetPaused other`
- `int PACKET_ID`  
  _final_
- `boolean paused`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ServerSetPaused clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ServerSetPaused deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ServerSetPaused)`
- **ctor** `return(this.paused == other.paused)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public ServerSetPaused()`
- **method** `public ServerSetPaused(boolean paused)`
- **method** `public ServerSetPaused(@Nonnull ServerSetPaused other)`
- **method** `new ServerSetPaused()`
- **method** `new ServerSetPaused()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.paused ? 1 : 0)`

