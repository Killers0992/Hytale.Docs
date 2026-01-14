# protocol/packets/world/UpdateWeather.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/UpdateWeather.java`

## Types

### class `UpdateWeather`

```java
public class UpdateWeather implements Packet /* */
```

#### Fields

- `UpdateWeather copy`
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
- `UpdateWeather obj`
- `return obj`
- `UpdateWeather other`
- `int PACKET_ID`  
  _final_
- `float transitionSeconds`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int weatherIndex`  
  _public_

#### Methods / Constructors

- **method** `UpdateWeather clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateWeather deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `getFloatLE(offset + 4)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof UpdateWeather)`
- **ctor** `return(this.weatherIndex == other.weatherIndex && this.transitionSeconds == other.transitionSeconds)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public UpdateWeather()`
- **method** `public UpdateWeather(int weatherIndex, float transitionSeconds)`
- **method** `public UpdateWeather(@Nonnull UpdateWeather other)`
- **method** `new UpdateWeather()`
- **method** `new UpdateWeather()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.transitionSeconds)`
- **ctor** `writeIntLE(this.weatherIndex)`

