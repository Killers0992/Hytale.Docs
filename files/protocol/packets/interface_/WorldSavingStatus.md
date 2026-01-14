# protocol/packets/interface_/WorldSavingStatus.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/WorldSavingStatus.java`

## Types

### class `WorldSavingStatus`

```java
public class WorldSavingStatus implements Packet /* */
```

#### Fields

- `WorldSavingStatus copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `boolean isWorldSaving`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `WorldSavingStatus obj`
- `return obj`
- `WorldSavingStatus other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `WorldSavingStatus clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `WorldSavingStatus deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof WorldSavingStatus)`
- **ctor** `return(this.isWorldSaving == other.isWorldSaving)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **method** `public WorldSavingStatus()`
- **method** `public WorldSavingStatus(boolean isWorldSaving)`
- **method** `public WorldSavingStatus(@Nonnull WorldSavingStatus other)`
- **method** `new WorldSavingStatus()`
- **method** `new WorldSavingStatus()`
- **ctor** `writeByte(this.isWorldSaving ? 1 : 0)`

