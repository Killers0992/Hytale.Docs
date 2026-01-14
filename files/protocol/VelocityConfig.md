# protocol/VelocityConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/VelocityConfig.java`

## Types

### class `VelocityConfig`

```java
public class VelocityConfig
```

#### Fields

- `float airResistance`  
  _public_
- `float airResistanceMax`  
  _public_
- `VelocityConfig copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float groundResistance`  
  _public_
- `float groundResistanceMax`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `VelocityConfig obj`
- `return obj`
- `VelocityConfig other`
- `VelocityThresholdStyle style`  
  _public_
- `float threshold`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `VelocityConfig clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `VelocityConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 21 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 12)`
- **ctor** `getFloatLE(offset + 16)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof VelocityConfig)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **method** `public VelocityConfig(float groundResistance, float groundResistanceMax, float airResistance, float airResistanceMax, float threshold, @Nonnull VelocityThresholdStyle style)`
- **method** `public VelocityConfig(@Nonnull VelocityConfig other)`
- **method** `new VelocityConfig()`
- **method** `new VelocityConfig()`
- **method** `public VelocityConfig()`
- **ctor** `writeFloatLE(this.groundResistance)`
- **ctor** `writeFloatLE(this.groundResistanceMax)`
- **ctor** `writeFloatLE(this.airResistance)`
- **ctor** `writeFloatLE(this.airResistanceMax)`
- **ctor** `writeFloatLE(this.threshold)`

