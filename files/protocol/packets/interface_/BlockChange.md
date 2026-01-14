# protocol/packets/interface_/BlockChange.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/BlockChange.java`

## Types

### class `BlockChange`

```java
public class BlockChange
```

#### Fields

- `int block`  
  _public_
- `BlockChange copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BlockChange obj`
- `return obj`
- `BlockChange other`
- `byte rotation`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int x`  
  _public_
- `int y`  
  _public_
- `int z`  
  _public_

#### Methods / Constructors

- **method** `public BlockChange()`
- **method** `public BlockChange(int x, int y, int z, int block, byte rotation)`
- **method** `public BlockChange(@Nonnull BlockChange other)`
- **method** `new BlockChange()`
- **method** `new BlockChange()`
- **method** `BlockChange clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BlockChange deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 17 bytes")`
- **ctor** `getByte(offset + 16)`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BlockChange)`
- **ctor** `return(this.x == other.x && this.y == other.y && this.z == other.z && this.block == other.block && this.rotation == other.rotation)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.rotation)`
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.y)`
- **ctor** `writeIntLE(this.z)`
- **ctor** `writeIntLE(this.block)`

