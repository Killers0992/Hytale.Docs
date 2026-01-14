# protocol/BlockFlags.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BlockFlags.java`

## Types

### class `BlockFlags`

```java
public class BlockFlags
```

#### Fields

- `BlockFlags copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean isStackable`  
  _public_
- `boolean isUsable`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BlockFlags obj`
- `return obj`
- `BlockFlags other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BlockFlags()`
- **method** `public BlockFlags(boolean isUsable, boolean isStackable)`
- **method** `public BlockFlags(@Nonnull BlockFlags other)`
- **method** `new BlockFlags()`
- **method** `new BlockFlags()`
- **method** `BlockFlags clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BlockFlags deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BlockFlags)`
- **ctor** `return(this.isUsable == other.isUsable && this.isStackable == other.isStackable)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.isUsable ? 1 : 0)`
- **ctor** `writeByte(this.isStackable ? 1 : 0)`

