# protocol/packets/world/ServerSetBlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/ServerSetBlock.java`

## Types

### class `ServerSetBlock`

```java
public class ServerSetBlock implements Packet
```

#### Fields

- `int blockId`  
  _public_
- `ServerSetBlock copy`
- `return copy`
- `return false`
- `short filler`  
  _public_
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `ServerSetBlock obj`
- `return obj`
- `ServerSetBlock other`
- `int PACKET_ID`  
  _final_
- `byte rotation`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int x`  
  _public_
- `int y`  
  _public_
- `int z`  
  _public_

#### Methods / Constructors

- **method** `ServerSetBlock clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ServerSetBlock deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 19 bytes")`
- **ctor** `getByte(offset + 18)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getShortLE(offset + 16)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ServerSetBlock)`
- **ctor** `return(this.x == other.x && this.y == other.y && this.z == other.z && this.blockId == other.blockId && this.filler == other.filler && this.rotation == other.rotation)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public ServerSetBlock()`
- **method** `public ServerSetBlock(int x, int y, int z, int blockId, short filler, byte rotation)`
- **method** `public ServerSetBlock(@Nonnull ServerSetBlock other)`
- **method** `new ServerSetBlock()`
- **method** `new ServerSetBlock()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.rotation)`
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.y)`
- **ctor** `writeIntLE(this.z)`
- **ctor** `writeIntLE(this.blockId)`
- **ctor** `writeShortLE(this.filler)`

