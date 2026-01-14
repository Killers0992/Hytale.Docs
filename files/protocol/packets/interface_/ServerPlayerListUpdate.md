# protocol/packets/interface_/ServerPlayerListUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/ServerPlayerListUpdate.java`

## Types

### class `ServerPlayerListUpdate`

```java
public class ServerPlayerListUpdate
```

#### Fields

- `ServerPlayerListUpdate copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `ServerPlayerListUpdate obj`
- `return obj`
- `ServerPlayerListUpdate other`
- `return true`
- `UUID uuid`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `UUID worldUuid`  
  _public_

#### Methods / Constructors

- **method** `ServerPlayerListUpdate clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ServerPlayerListUpdate deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 32 bytes")`
- **ctor** `hash(new Object[] { this.uuid, this.worldUuid })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ServerPlayerListUpdate)`
- **ctor** `readUUID(buf, offset + 0)`
- **ctor** `readUUID(buf, offset + 16)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public ServerPlayerListUpdate(@Nonnull UUID uuid, @Nonnull UUID worldUuid)`
- **method** `public ServerPlayerListUpdate(@Nonnull ServerPlayerListUpdate other)`
- **method** `new ServerPlayerListUpdate()`
- **method** `new ServerPlayerListUpdate()`
- **method** `public ServerPlayerListUpdate()`
- **method** `new UUID(0L, 0L)`
- **method** `new UUID(0L, 0L)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeUUID(buf, this.uuid)`
- **ctor** `writeUUID(buf, this.worldUuid)`

