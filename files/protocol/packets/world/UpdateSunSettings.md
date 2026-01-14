# protocol/packets/world/UpdateSunSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/UpdateSunSettings.java`

## Types

### class `UpdateSunSettings`

```java
public class UpdateSunSettings implements Packet /* */
```

#### Fields

- `float angleRadians`  
  _public_
- `UpdateSunSettings copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float heightPercentage`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `UpdateSunSettings obj`
- `return obj`
- `UpdateSunSettings other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateSunSettings clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateSunSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof UpdateSunSettings)`
- **ctor** `return(this.heightPercentage == other.heightPercentage && this.angleRadians == other.angleRadians)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public UpdateSunSettings()`
- **method** `public UpdateSunSettings(float heightPercentage, float angleRadians)`
- **method** `public UpdateSunSettings(@Nonnull UpdateSunSettings other)`
- **method** `new UpdateSunSettings()`
- **method** `new UpdateSunSettings()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.heightPercentage)`
- **ctor** `writeFloatLE(this.angleRadians)`

