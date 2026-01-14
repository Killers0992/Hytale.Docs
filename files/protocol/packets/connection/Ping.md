# protocol/packets/connection/Ping.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/connection/Ping.java`

## Types

### class `Ping`

```java
public class Ping implements Packet /* */
```

#### Fields

- `Ping copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int id`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int lastPingValueDirect`  
  _public_
- `int lastPingValueRaw`  
  _public_
- `int lastPingValueTick`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `Ping obj`
- `return obj`
- `Ping other`
- `int PACKET_ID`  
  _final_
- `InstantData time`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `Ping clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Ping deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 29 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 25)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.time != null)`
- **ctor** `if(obj instanceof Ping)`
- **method** `public Ping()`
- **method** `public Ping(int id, @Nullable InstantData time, int lastPingValueRaw, int lastPingValueDirect, int lastPingValueTick)`
- **method** `public Ping(@Nonnull Ping other)`
- **method** `new Ping()`
- **method** `new Ping()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.id)`
- **ctor** `writeIntLE(this.lastPingValueRaw)`
- **ctor** `writeIntLE(this.lastPingValueDirect)`
- **ctor** `writeIntLE(this.lastPingValueTick)`
- **ctor** `writeZero(12)`

