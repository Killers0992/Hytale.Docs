# protocol/RailPoint.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/RailPoint.java`

## Types

### class `RailPoint`

```java
public class RailPoint
```

#### Fields

- `RailPoint copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `Vector3f normal`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `RailPoint obj`
- `return obj`
- `RailPoint other`
- `Vector3f point`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `RailPoint clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `RailPoint deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 13)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 25 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `hash(new Object[] { this.point, this.normal })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.point != null)`
- **ctor** `if(this.normal != null)`
- **ctor** `if(obj instanceof RailPoint)`
- **method** `public RailPoint()`
- **method** `public RailPoint(@Nullable Vector3f point, @Nullable Vector3f normal)`
- **method** `public RailPoint(@Nonnull RailPoint other)`
- **method** `new RailPoint()`
- **method** `new RailPoint()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

