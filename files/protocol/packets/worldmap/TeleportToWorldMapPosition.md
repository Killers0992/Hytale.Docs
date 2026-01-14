# protocol/packets/worldmap/TeleportToWorldMapPosition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/worldmap/TeleportToWorldMapPosition.java`

## Types

### class `TeleportToWorldMapPosition`

```java
public class TeleportToWorldMapPosition implements Packet /* */
```

#### Fields

- `TeleportToWorldMapPosition copy`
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
- `TeleportToWorldMapPosition obj`
- `return obj`
- `TeleportToWorldMapPosition other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int x`  
  _public_
- `int y`  
  _public_

#### Methods / Constructors

- **method** `TeleportToWorldMapPosition clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `TeleportToWorldMapPosition deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof TeleportToWorldMapPosition)`
- **ctor** `return(this.x == other.x && this.y == other.y)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public TeleportToWorldMapPosition()`
- **method** `public TeleportToWorldMapPosition(int x, int y)`
- **method** `public TeleportToWorldMapPosition(@Nonnull TeleportToWorldMapPosition other)`
- **method** `new TeleportToWorldMapPosition()`
- **method** `new TeleportToWorldMapPosition()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.y)`

