# protocol/packets/player/JoinWorld.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/JoinWorld.java`

## Types

### class `JoinWorld`

```java
public class JoinWorld implements Packet /* */
```

#### Fields

- `boolean clearWorld`  
  _public_
- `JoinWorld copy`
- `return copy`
- `boolean fadeInOut`  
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
- `JoinWorld obj`
- `return obj`
- `JoinWorld other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `UUID worldUuid`  
  _public_

#### Methods / Constructors

- **method** `JoinWorld clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `JoinWorld deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 18 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof JoinWorld)`
- **method** `public JoinWorld(boolean clearWorld, boolean fadeInOut, @Nonnull UUID worldUuid)`
- **method** `public JoinWorld(@Nonnull JoinWorld other)`
- **method** `new JoinWorld()`
- **method** `new JoinWorld()`
- **method** `public JoinWorld()`
- **ctor** `readUUID(buf, offset + 2)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `new UUID(0L, 0L)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.clearWorld ? 1 : 0)`
- **ctor** `writeByte(this.fadeInOut ? 1 : 0)`
- **ctor** `writeUUID(buf, this.worldUuid)`

