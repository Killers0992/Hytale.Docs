# protocol/ChargingDelay.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ChargingDelay.java`

## Types

### class `ChargingDelay`

```java
public class ChargingDelay
```

#### Fields

- `ChargingDelay copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `float maxDelay`  
  _public_
- `float maxHealth`  
  _public_
- `float maxTotalDelay`  
  _public_
- `float minDelay`  
  _public_
- `float minHealth`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `ChargingDelay obj`
- `return obj`
- `ChargingDelay other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public ChargingDelay()`
- **method** `public ChargingDelay(float minDelay, float maxDelay, float maxTotalDelay, float minHealth, float maxHealth)`
- **method** `public ChargingDelay(@Nonnull ChargingDelay other)`
- **method** `new ChargingDelay()`
- **method** `new ChargingDelay()`
- **method** `ChargingDelay clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ChargingDelay deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 20 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 12)`
- **ctor** `getFloatLE(offset + 16)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ChargingDelay)`
- **ctor** `return(this.minDelay == other.minDelay && this.maxDelay == other.maxDelay && this.maxTotalDelay == other.maxTotalDelay && this.minHealth == other.minHealth && this.maxHealth == other.maxHealth)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.minDelay)`
- **ctor** `writeFloatLE(this.maxDelay)`
- **ctor** `writeFloatLE(this.maxTotalDelay)`
- **ctor** `writeFloatLE(this.minHealth)`
- **ctor** `writeFloatLE(this.maxHealth)`

