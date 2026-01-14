# protocol/FluidFXMovementSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/FluidFXMovementSettings.java`

## Types

### class `FluidFXMovementSettings`

```java
public class FluidFXMovementSettings
```

#### Fields

- `FluidFXMovementSettings copy`
- `return copy`
- `float entryVelocityMultiplier`  
  _public_
- `return false`
- `float fieldOfViewMultiplier`  
  _public_
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float horizontalSpeedMultiplier`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `FluidFXMovementSettings obj`
- `return obj`
- `FluidFXMovementSettings other`
- `float sinkSpeed`  
  _public_
- `float swimDownSpeed`  
  _public_
- `float swimUpSpeed`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `FluidFXMovementSettings clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `FluidFXMovementSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 24 bytes")`
- **method** `public FluidFXMovementSettings()`
- **method** `public FluidFXMovementSettings(float swimUpSpeed, float swimDownSpeed, float sinkSpeed, float horizontalSpeedMultiplier, float fieldOfViewMultiplier, float entryVelocityMultiplier)`
- **method** `public FluidFXMovementSettings(@Nonnull FluidFXMovementSettings other)`
- **method** `new FluidFXMovementSettings()`
- **method** `new FluidFXMovementSettings()`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 12)`
- **ctor** `getFloatLE(offset + 16)`
- **ctor** `getFloatLE(offset + 20)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof FluidFXMovementSettings)`
- **ctor** `return(this.swimUpSpeed == other.swimUpSpeed && this.swimDownSpeed == other.swimDownSpeed && this.sinkSpeed == other.sinkSpeed && this.horizontalSpeedMultiplier == other.horizontalSpeedMultiplier && this.fieldOfViewMultiplier == other.fieldOfViewMultiplier && this.entryVelocityMultiplier == other.entryVelocityMultiplier)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.swimUpSpeed)`
- **ctor** `writeFloatLE(this.swimDownSpeed)`
- **ctor** `writeFloatLE(this.sinkSpeed)`
- **ctor** `writeFloatLE(this.horizontalSpeedMultiplier)`
- **ctor** `writeFloatLE(this.fieldOfViewMultiplier)`
- **ctor** `writeFloatLE(this.entryVelocityMultiplier)`

