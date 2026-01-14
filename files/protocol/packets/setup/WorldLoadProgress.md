# protocol/packets/setup/WorldLoadProgress.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/setup/WorldLoadProgress.java`

## Types

### class `WorldLoadProgress`

```java
public class WorldLoadProgress implements Packet /* */
```

#### Fields

- `WorldLoadProgress copy`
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
- `byte nullBits`
- `byte nullBits`
- `WorldLoadProgress obj`
- `return obj`
- `WorldLoadProgress other`
- `int PACKET_ID`  
  _final_
- `int percentComplete`  
  _public_
- `int percentCompleteSubitem`  
  _public_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `String status`  
  _public_
- `int statusLen`
- `int statusLen`
- `int statusVarLen`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `WorldLoadProgress clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `WorldLoadProgress deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid string length for Status")`
- **ctor** `error("Status exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Status")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(statusLen < 0)`
- **ctor** `if(statusLen > 4096000)`
- **ctor** `if(obj instanceof WorldLoadProgress)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Status", statusLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.status)`
- **ctor** `stringTooLong("Status", statusLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **method** `public WorldLoadProgress()`
- **method** `public WorldLoadProgress(@Nullable String status, int percentComplete, int percentCompleteSubitem)`
- **method** `public WorldLoadProgress(@Nonnull WorldLoadProgress other)`
- **method** `new WorldLoadProgress()`
- **method** `new WorldLoadProgress()`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.percentComplete)`
- **ctor** `writeIntLE(this.percentCompleteSubitem)`
- **ctor** `writeVarString(buf, this.status, 4096000)`

