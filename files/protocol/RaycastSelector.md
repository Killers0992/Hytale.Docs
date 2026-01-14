# protocol/RaycastSelector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/RaycastSelector.java`

## Types

### class `RaycastSelector`

```java
public class RaycastSelector extends Selector /* */
```

#### Fields

- `int blockTagIndex`  
  _public_
- `RaycastSelector copy`
- `return copy`
- `int distance`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean ignoreEmptyCollisionMaterial`  
  _public_
- `boolean ignoreFluids`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `RaycastSelector obj`
- `return obj`
- `Vector3f offset`  
  _public_
- `RaycastSelector other`
- `int startPos`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `RaycastSelector clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `RaycastSelector deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 23 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.offset != null)`
- **ctor** `if(obj instanceof RaycastSelector)`
- **method** `public RaycastSelector(@Nullable Vector3f offset, int distance, int blockTagIndex, boolean ignoreFluids, boolean ignoreEmptyCollisionMaterial)`
- **method** `public RaycastSelector(@Nonnull RaycastSelector other)`
- **method** `new RaycastSelector()`
- **method** `new RaycastSelector()`
- **method** `public RaycastSelector()`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.ignoreFluids ? 1 : 0)`
- **ctor** `writeByte(this.ignoreEmptyCollisionMaterial ? 1 : 0)`
- **ctor** `writeIntLE(this.distance)`
- **ctor** `writeIntLE(this.blockTagIndex)`
- **ctor** `writerIndex()`
- **ctor** `writeZero(12)`

