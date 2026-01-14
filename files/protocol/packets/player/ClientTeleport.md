# protocol/packets/player/ClientTeleport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/ClientTeleport.java`

## Types

### class `ClientTeleport`

```java
public class ClientTeleport implements Packet
```

#### Fields

- `ClientTeleport copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `ModelTransform modelTransform`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `ClientTeleport obj`
- `return obj`
- `ClientTeleport other`
- `int PACKET_ID`  
  _final_
- `boolean resetVelocity`  
  _public_
- `byte teleportId`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public ClientTeleport()`
- **method** `public ClientTeleport(byte teleportId, @Nullable ModelTransform modelTransform, boolean resetVelocity)`
- **method** `public ClientTeleport(@Nonnull ClientTeleport other)`
- **method** `new ClientTeleport()`
- **method** `new ClientTeleport()`
- **method** `ClientTeleport clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ClientTeleport deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 2)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 52 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset + 1)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.modelTransform != null)`
- **ctor** `if(obj instanceof ClientTeleport)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.teleportId)`
- **ctor** `writeByte(this.resetVelocity ? 1 : 0)`
- **ctor** `writeZero(49)`

