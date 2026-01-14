# protocol/BlockMount.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BlockMount.java`

## Types

### class `BlockMount`

```java
public class BlockMount
```

#### Fields

- `int blockTypeId`  
  _public_
- `BlockMount copy`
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
- `BlockMount obj`
- `return obj`
- `Vector3f orientation`  
  _public_
- `BlockMount other`
- `Vector3f position`  
  _public_
- `return true`
- `BlockMountType type`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BlockMount(@Nonnull BlockMountType type, @Nullable Vector3f position, @Nullable Vector3f orientation, int blockTypeId)`
- **method** `public BlockMount(@Nonnull BlockMount other)`
- **method** `new BlockMount()`
- **method** `new BlockMount()`
- **method** `public BlockMount()`
- **method** `BlockMount clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BlockMount deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 2)`
- **ctor** `deserialize(buf, offset + 14)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 30 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 26)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.position != null)`
- **ctor** `if(this.orientation != null)`
- **ctor** `if(obj instanceof BlockMount)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.blockTypeId)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

