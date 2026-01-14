# protocol/IntersectionHighlight.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/IntersectionHighlight.java`

## Types

### class `IntersectionHighlight`

```java
public class IntersectionHighlight
```

#### Fields

- `IntersectionHighlight copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `Color highlightColor`  
  _public_
- `float highlightThreshold`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `IntersectionHighlight obj`
- `return obj`
- `IntersectionHighlight other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `IntersectionHighlight clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `IntersectionHighlight deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.highlightColor != null)`
- **ctor** `if(obj instanceof IntersectionHighlight)`
- **method** `public IntersectionHighlight()`
- **method** `public IntersectionHighlight(float highlightThreshold, @Nullable Color highlightColor)`
- **method** `public IntersectionHighlight(@Nonnull IntersectionHighlight other)`
- **method** `new IntersectionHighlight()`
- **method** `new IntersectionHighlight()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.highlightThreshold)`
- **ctor** `writeZero(3)`

