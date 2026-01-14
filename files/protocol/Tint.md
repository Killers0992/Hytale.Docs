# protocol/Tint.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Tint.java`

## Types

### class `Tint`

```java
public class Tint
```

#### Fields

- `int back`  
  _public_
- `int bottom`  
  _public_
- `Tint copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int front`  
  _public_
- `int left`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `Tint obj`
- `return obj`
- `Tint other`
- `int right`  
  _public_
- `int top`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `Tint clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Tint deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 24 bytes")`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 16)`
- **ctor** `getIntLE(offset + 20)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof Tint)`
- **ctor** `return(this.top == other.top && this.bottom == other.bottom && this.front == other.front && this.back == other.back && this.left == other.left && this.right == other.right)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public Tint()`
- **method** `public Tint(int top, int bottom, int front, int back, int left, int right)`
- **method** `public Tint(@Nonnull Tint other)`
- **method** `new Tint()`
- **method** `new Tint()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.top)`
- **ctor** `writeIntLE(this.bottom)`
- **ctor** `writeIntLE(this.front)`
- **ctor** `writeIntLE(this.back)`
- **ctor** `writeIntLE(this.left)`
- **ctor** `writeIntLE(this.right)`

