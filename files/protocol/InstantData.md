# protocol/InstantData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/InstantData.java`

## Types

### class `InstantData`

```java
public class InstantData
```

#### Fields

- `InstantData copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int nanos`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `InstantData obj`
- `return obj`
- `InstantData other`
- `long seconds`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `InstantData clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `InstantData deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 12 bytes")`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getLongLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof InstantData)`
- **method** `public InstantData()`
- **method** `public InstantData(long seconds, int nanos)`
- **method** `public InstantData(@Nonnull InstantData other)`
- **method** `new InstantData()`
- **method** `new InstantData()`
- **ctor** `return(this.seconds == other.seconds && this.nanos == other.nanos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.nanos)`
- **ctor** `writeLongLE(this.seconds)`

