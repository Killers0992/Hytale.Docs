# protocol/packets/player/ClientPlaceBlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/ClientPlaceBlock.java`

## Types

### class `ClientPlaceBlock`

```java
public class ClientPlaceBlock implements Packet
```

#### Fields

- `ClientPlaceBlock copy`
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
- `byte nullBits`
- `byte nullBits`
- `ClientPlaceBlock obj`
- `return obj`
- `ClientPlaceBlock other`
- `int PACKET_ID`  
  _final_
- `int placedBlockId`  
  _public_
- `BlockPosition position`  
  _public_
- `BlockRotation rotation`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public ClientPlaceBlock()`
- **method** `public ClientPlaceBlock(@Nullable BlockPosition position, @Nullable BlockRotation rotation, int placedBlockId)`
- **method** `public ClientPlaceBlock(@Nonnull ClientPlaceBlock other)`
- **method** `new ClientPlaceBlock()`
- **method** `new ClientPlaceBlock()`
- **method** `ClientPlaceBlock clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ClientPlaceBlock deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 13)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 20 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 16)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.position != null)`
- **ctor** `if(this.rotation != null)`
- **ctor** `if(obj instanceof ClientPlaceBlock)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.placedBlockId)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(3)`

