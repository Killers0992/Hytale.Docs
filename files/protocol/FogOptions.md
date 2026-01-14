# protocol/FogOptions.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/FogOptions.java`

## Types

### class `FogOptions`

```java
public class FogOptions
```

#### Fields

- `FogOptions copy`
- `return copy`
- `float effectiveViewDistanceMultiplier`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float fogFarViewDistance`  
  _public_
- `float fogHeightCameraFixed`  
  _public_
- `float fogHeightCameraOffset`  
  _public_
- `boolean fogHeightCameraOverriden`  
  _public_
- `boolean ignoreFogLimits`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `FogOptions obj`
- `return obj`
- `FogOptions other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `FogOptions clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `FogOptions deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 18 bytes")`
- **method** `public FogOptions()`
- **method** `public FogOptions(boolean ignoreFogLimits, float effectiveViewDistanceMultiplier, float fogFarViewDistance, float fogHeightCameraOffset, boolean fogHeightCameraOverriden, float fogHeightCameraFixed)`
- **method** `public FogOptions(@Nonnull FogOptions other)`
- **method** `new FogOptions()`
- **method** `new FogOptions()`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getFloatLE(offset + 9)`
- **ctor** `getFloatLE(offset + 14)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof FogOptions)`
- **ctor** `return(this.ignoreFogLimits == other.ignoreFogLimits && this.effectiveViewDistanceMultiplier == other.effectiveViewDistanceMultiplier && this.fogFarViewDistance == other.fogFarViewDistance && this.fogHeightCameraOffset == other.fogHeightCameraOffset && this.fogHeightCameraOverriden == other.fogHeightCameraOverriden && this.fogHeightCameraFixed == other.fogHeightCameraFixed)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.ignoreFogLimits ? 1 : 0)`
- **ctor** `writeByte(this.fogHeightCameraOverriden ? 1 : 0)`
- **ctor** `writeFloatLE(this.effectiveViewDistanceMultiplier)`
- **ctor** `writeFloatLE(this.fogFarViewDistance)`
- **ctor** `writeFloatLE(this.fogHeightCameraOffset)`
- **ctor** `writeFloatLE(this.fogHeightCameraFixed)`

