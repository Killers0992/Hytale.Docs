# protocol/packets/window/ClientOpenWindow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/window/ClientOpenWindow.java`

## Types

### class `ClientOpenWindow`

```java
public class ClientOpenWindow implements Packet /* */
```

#### Fields

- `ClientOpenWindow copy`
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
- `ClientOpenWindow obj`
- `return obj`
- `ClientOpenWindow other`
- `int PACKET_ID`  
  _final_
- `return true`
- `WindowType type`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public ClientOpenWindow(@Nonnull WindowType type)`
- **method** `public ClientOpenWindow(@Nonnull ClientOpenWindow other)`
- **method** `new ClientOpenWindow()`
- **method** `new ClientOpenWindow()`
- **method** `public ClientOpenWindow()`
- **method** `ClientOpenWindow clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ClientOpenWindow deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.type, other.type)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.type })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ClientOpenWindow)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_

