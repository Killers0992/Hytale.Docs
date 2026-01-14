# protocol/WiggleWeights.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/WiggleWeights.java`

## Types

### class `WiggleWeights`

```java
public class WiggleWeights
```

#### Fields

- `WiggleWeights copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `WiggleWeights obj`
- `return obj`
- `WiggleWeights other`
- `float pitch`  
  _public_
- `float pitchDeceleration`  
  _public_
- `float roll`  
  _public_
- `float rollDeceleration`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `float x`  
  _public_
- `float xDeceleration`  
  _public_
- `float y`  
  _public_
- `float yDeceleration`  
  _public_
- `float z`  
  _public_
- `float zDeceleration`  
  _public_

#### Methods / Constructors

- **method** `WiggleWeights clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `WiggleWeights deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 40 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 12)`
- **ctor** `getFloatLE(offset + 16)`
- **ctor** `getFloatLE(offset + 20)`
- **ctor** `getFloatLE(offset + 24)`
- **ctor** `getFloatLE(offset + 28)`
- **ctor** `getFloatLE(offset + 32)`
- **ctor** `getFloatLE(offset + 36)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof WiggleWeights)`
- **ctor** `return(this.x == other.x && this.xDeceleration == other.xDeceleration && this.y == other.y && this.yDeceleration == other.yDeceleration && this.z == other.z && this.zDeceleration == other.zDeceleration && this.roll == other.roll && this.rollDeceleration == other.rollDeceleration && this.pitch == other.pitch && this.pitchDeceleration == other.pitchDeceleration)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **method** `public WiggleWeights()`
- **method** `public WiggleWeights(float x, float xDeceleration, float y, float yDeceleration, float z, float zDeceleration, float roll, float rollDeceleration, float pitch, float pitchDeceleration)`
- **method** `public WiggleWeights(@Nonnull WiggleWeights other)`
- **method** `new WiggleWeights()`
- **method** `new WiggleWeights()`
- **ctor** `writeFloatLE(this.x)`
- **ctor** `writeFloatLE(this.xDeceleration)`
- **ctor** `writeFloatLE(this.y)`
- **ctor** `writeFloatLE(this.yDeceleration)`
- **ctor** `writeFloatLE(this.z)`
- **ctor** `writeFloatLE(this.zDeceleration)`
- **ctor** `writeFloatLE(this.roll)`
- **ctor** `writeFloatLE(this.rollDeceleration)`
- **ctor** `writeFloatLE(this.pitch)`
- **ctor** `writeFloatLE(this.pitchDeceleration)`

