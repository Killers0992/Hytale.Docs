# protocol/packets/connection/Pong.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/connection/Pong.java`

## Types

### class `Pong`

```java
public class Pong implements Packet
```

#### Fields

- `Pong copy`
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
- `byte nullBits`
- `byte nullBits`
- `Pong obj`
- `return obj`
- `Pong other`
- `int PACKET_ID`  
  _final_
- `short packetQueueSize`  
  _public_
- `InstantData time`  
  _public_
- `return true`
- `PongType type`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `Pong clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Pong deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 20 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getShortLE(offset + 18)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.time != null)`
- **ctor** `if(obj instanceof Pong)`
- **method** `public Pong(int id, @Nullable InstantData time, @Nonnull PongType type, short packetQueueSize)`
- **method** `public Pong(@Nonnull Pong other)`
- **method** `new Pong()`
- **method** `new Pong()`
- **method** `public Pong()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.id)`
- **ctor** `writeShortLE(this.packetQueueSize)`
- **ctor** `writeZero(12)`

