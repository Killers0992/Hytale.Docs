# protocol/AOECylinderSelector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AOECylinderSelector.java`

## Types

### class `AOECylinderSelector`

```java
public class AOECylinderSelector extends Selector /* */
```

#### Fields

- `AOECylinderSelector copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float height`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `AOECylinderSelector obj`
- `return obj`
- `Vector3f offset`  
  _public_
- `AOECylinderSelector other`
- `float range`  
  _public_
- `int startPos`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AOECylinderSelector()`
- **method** `public AOECylinderSelector(float range, float height, @Nullable Vector3f offset)`
- **method** `public AOECylinderSelector(@Nonnull AOECylinderSelector other)`
- **method** `new AOECylinderSelector()`
- **method** `new AOECylinderSelector()`
- **method** `AOECylinderSelector clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AOECylinderSelector deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 9)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 21 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getFloatLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.offset != null)`
- **ctor** `if(obj instanceof AOECylinderSelector)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.range)`
- **ctor** `writeFloatLE(this.height)`
- **ctor** `writerIndex()`
- **ctor** `writeZero(12)`

