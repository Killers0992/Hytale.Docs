# protocol/packets/setup/SetTimeDilation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/setup/SetTimeDilation.java`

## Types

### class `SetTimeDilation`

```java
public class SetTimeDilation implements Packet /* */
```

#### Fields

- `SetTimeDilation copy`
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
- `SetTimeDilation obj`
- `return obj`
- `SetTimeDilation other`
- `int PACKET_ID`  
  _final_
- `float timeDilation`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetTimeDilation clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetTimeDilation deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SetTimeDilation)`
- **ctor** `return(this.timeDilation == other.timeDilation)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetTimeDilation()`
- **method** `public SetTimeDilation(float timeDilation)`
- **method** `public SetTimeDilation(@Nonnull SetTimeDilation other)`
- **method** `new SetTimeDilation()`
- **method** `new SetTimeDilation()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.timeDilation)`

