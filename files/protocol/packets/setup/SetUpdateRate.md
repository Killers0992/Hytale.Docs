# protocol/packets/setup/SetUpdateRate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/setup/SetUpdateRate.java`

## Types

### class `SetUpdateRate`

```java
public class SetUpdateRate implements Packet /* */
```

#### Fields

- `SetUpdateRate copy`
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
- `SetUpdateRate obj`
- `return obj`
- `SetUpdateRate other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int updatesPerSecond`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetUpdateRate clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetUpdateRate deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SetUpdateRate)`
- **ctor** `return(this.updatesPerSecond == other.updatesPerSecond)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetUpdateRate()`
- **method** `public SetUpdateRate(int updatesPerSecond)`
- **method** `public SetUpdateRate(@Nonnull SetUpdateRate other)`
- **method** `new SetUpdateRate()`
- **method** `new SetUpdateRate()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.updatesPerSecond)`

