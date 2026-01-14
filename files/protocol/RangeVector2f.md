# protocol/RangeVector2f.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/RangeVector2f.java`

## Types

### class `RangeVector2f`

```java
public class RangeVector2f
```

#### Fields

- `RangeVector2f copy`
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
- `RangeVector2f obj`
- `return obj`
- `RangeVector2f other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `Rangef x`  
  _public_
- `Rangef y`  
  _public_

#### Methods / Constructors

- **method** `RangeVector2f clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `RangeVector2f deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 9)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 17 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `hash(new Object[] { this.x, this.y })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.x != null)`
- **ctor** `if(this.y != null)`
- **ctor** `if(obj instanceof RangeVector2f)`
- **method** `public RangeVector2f()`
- **method** `public RangeVector2f(@Nullable Rangef x, @Nullable Rangef y)`
- **method** `public RangeVector2f(@Nonnull RangeVector2f other)`
- **method** `new RangeVector2f()`
- **method** `new RangeVector2f()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(8)`

