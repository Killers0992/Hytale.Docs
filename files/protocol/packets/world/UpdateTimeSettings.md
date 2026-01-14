# protocol/packets/world/UpdateTimeSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/UpdateTimeSettings.java`

## Types

### class `UpdateTimeSettings`

```java
public class UpdateTimeSettings implements Packet /* */
```

#### Fields

- `UpdateTimeSettings copy`
- `return copy`
- `int daytimeDurationSeconds`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int nighttimeDurationSeconds`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `UpdateTimeSettings obj`
- `return obj`
- `UpdateTimeSettings other`
- `int PACKET_ID`  
  _final_
- `boolean timePaused`  
  _public_
- `byte totalMoonPhases`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateTimeSettings clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateTimeSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 10 bytes")`
- **ctor** `getByte(offset + 8)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof UpdateTimeSettings)`
- **ctor** `return(this.daytimeDurationSeconds == other.daytimeDurationSeconds && this.nighttimeDurationSeconds == other.nighttimeDurationSeconds && this.totalMoonPhases == other.totalMoonPhases && this.timePaused == other.timePaused)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public UpdateTimeSettings()`
- **method** `public UpdateTimeSettings(int daytimeDurationSeconds, int nighttimeDurationSeconds, byte totalMoonPhases, boolean timePaused)`
- **method** `public UpdateTimeSettings(@Nonnull UpdateTimeSettings other)`
- **method** `new UpdateTimeSettings()`
- **method** `new UpdateTimeSettings()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.totalMoonPhases)`
- **ctor** `writeByte(this.timePaused ? 1 : 0)`
- **ctor** `writeIntLE(this.daytimeDurationSeconds)`
- **ctor** `writeIntLE(this.nighttimeDurationSeconds)`

