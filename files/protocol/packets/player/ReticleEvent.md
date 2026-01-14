# protocol/packets/player/ReticleEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/ReticleEvent.java`

## Types

### class `ReticleEvent`

```java
public class ReticleEvent implements Packet /* */
```

#### Fields

- `ReticleEvent copy`
- `return copy`
- `int eventIndex`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `ReticleEvent obj`
- `return obj`
- `ReticleEvent other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ReticleEvent clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ReticleEvent deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ReticleEvent)`
- **method** `public ReticleEvent()`
- **method** `public ReticleEvent(int eventIndex)`
- **method** `public ReticleEvent(@Nonnull ReticleEvent other)`
- **method** `new ReticleEvent()`
- **method** `new ReticleEvent()`
- **ctor** `return(this.eventIndex == other.eventIndex)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.eventIndex)`

