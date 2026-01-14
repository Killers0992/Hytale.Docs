# protocol/packets/player/SetBlockPlacementOverride.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/SetBlockPlacementOverride.java`

## Types

### class `SetBlockPlacementOverride`

```java
public class SetBlockPlacementOverride implements Packet /* */
```

#### Fields

- `SetBlockPlacementOverride copy`
- `return copy`
- `boolean enabled`  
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
- `SetBlockPlacementOverride obj`
- `return obj`
- `SetBlockPlacementOverride other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetBlockPlacementOverride clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetBlockPlacementOverride deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SetBlockPlacementOverride)`
- **ctor** `return(this.enabled == other.enabled)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetBlockPlacementOverride()`
- **method** `public SetBlockPlacementOverride(boolean enabled)`
- **method** `public SetBlockPlacementOverride(@Nonnull SetBlockPlacementOverride other)`
- **method** `new SetBlockPlacementOverride()`
- **method** `new SetBlockPlacementOverride()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.enabled ? 1 : 0)`

