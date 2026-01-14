# protocol/RangeVector3f.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/RangeVector3f.java`

## Types

### class `RangeVector3f`

```java
public class RangeVector3f
```

#### Fields

- `RangeVector3f copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `RangeVector3f obj`
- `return obj`
- `RangeVector3f other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `Rangef x`  
  _public_
- `Rangef y`  
  _public_
- `Rangef z`  
  _public_

#### Methods / Constructors

- **method** `RangeVector3f clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `RangeVector3f deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 9)`
- **ctor** `deserialize(buf, offset + 17)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 25 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `hash(new Object[] { this.x, this.y, this.z })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.x != null)`
- **ctor** `if(this.y != null)`
- **ctor** `if(this.z != null)`
- **ctor** `if(obj instanceof RangeVector3f)`
- **method** `public RangeVector3f()`
- **method** `public RangeVector3f(@Nullable Rangef x, @Nullable Rangef y, @Nullable Rangef z)`
- **method** `public RangeVector3f(@Nonnull RangeVector3f other)`
- **method** `new RangeVector3f()`
- **method** `new RangeVector3f()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(8)`

