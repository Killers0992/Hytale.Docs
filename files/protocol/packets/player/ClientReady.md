# protocol/packets/player/ClientReady.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/ClientReady.java`

## Types

### class `ClientReady`

```java
public class ClientReady implements Packet /* */
```

#### Fields

- `ClientReady copy`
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
- `ClientReady obj`
- `return obj`
- `ClientReady other`
- `int PACKET_ID`  
  _final_
- `boolean readyForChunks`  
  _public_
- `boolean readyForGameplay`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public ClientReady()`
- **method** `public ClientReady(boolean readyForChunks, boolean readyForGameplay)`
- **method** `public ClientReady(@Nonnull ClientReady other)`
- **method** `new ClientReady()`
- **method** `new ClientReady()`
- **method** `ClientReady clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ClientReady deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ClientReady)`
- **ctor** `return(this.readyForChunks == other.readyForChunks && this.readyForGameplay == other.readyForGameplay)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.readyForChunks ? 1 : 0)`
- **ctor** `writeByte(this.readyForGameplay ? 1 : 0)`

