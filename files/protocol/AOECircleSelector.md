# protocol/AOECircleSelector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AOECircleSelector.java`

## Types

### class `AOECircleSelector`

```java
public class AOECircleSelector extends Selector /* */
```

#### Fields

- `AOECircleSelector copy`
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
- `AOECircleSelector obj`
- `return obj`
- `Vector3f offset`  
  _public_
- `AOECircleSelector other`
- `float range`  
  _public_
- `int startPos`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AOECircleSelector()`
- **method** `public AOECircleSelector(float range, @Nullable Vector3f offset)`
- **method** `public AOECircleSelector(@Nonnull AOECircleSelector other)`
- **method** `new AOECircleSelector()`
- **method** `new AOECircleSelector()`
- **method** `AOECircleSelector clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AOECircleSelector deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 17 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.offset != null)`
- **ctor** `if(obj instanceof AOECircleSelector)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.range)`
- **ctor** `writerIndex()`
- **ctor** `writeZero(12)`

