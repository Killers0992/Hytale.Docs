# protocol/AppliedForce.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AppliedForce.java`

## Types

### class `AppliedForce`

```java
public class AppliedForce
```

#### Fields

- `boolean adjustVertical`  
  _public_
- `AppliedForce copy`
- `return copy`
- `Vector3f direction`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float force`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `AppliedForce obj`
- `return obj`
- `AppliedForce other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AppliedForce()`
- **method** `public AppliedForce(@Nullable Vector3f direction, boolean adjustVertical, float force)`
- **method** `public AppliedForce(@Nonnull AppliedForce other)`
- **method** `new AppliedForce()`
- **method** `new AppliedForce()`
- **method** `AppliedForce clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AppliedForce deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 18 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 14)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.direction != null)`
- **ctor** `if(obj instanceof AppliedForce)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.adjustVertical ? 1 : 0)`
- **ctor** `writeFloatLE(this.force)`
- **ctor** `writeZero(12)`

