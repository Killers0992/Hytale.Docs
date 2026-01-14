# protocol/packets/world/UpdateEditorWeatherOverride.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/UpdateEditorWeatherOverride.java`

## Types

### class `UpdateEditorWeatherOverride`

```java
public class UpdateEditorWeatherOverride implements Packet /* */
```

#### Fields

- `UpdateEditorWeatherOverride copy`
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
- `UpdateEditorWeatherOverride obj`
- `return obj`
- `UpdateEditorWeatherOverride other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int weatherIndex`  
  _public_

#### Methods / Constructors

- **method** `UpdateEditorWeatherOverride clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateEditorWeatherOverride deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof UpdateEditorWeatherOverride)`
- **ctor** `return(this.weatherIndex == other.weatherIndex)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public UpdateEditorWeatherOverride()`
- **method** `public UpdateEditorWeatherOverride(int weatherIndex)`
- **method** `public UpdateEditorWeatherOverride(@Nonnull UpdateEditorWeatherOverride other)`
- **method** `new UpdateEditorWeatherOverride()`
- **method** `new UpdateEditorWeatherOverride()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.weatherIndex)`

