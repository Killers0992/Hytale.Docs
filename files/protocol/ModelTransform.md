# protocol/ModelTransform.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ModelTransform.java`

## Types

### class `ModelTransform`

```java
public class ModelTransform
```

#### Fields

- `Direction bodyOrientation`  
  _public_
- `ModelTransform copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `Direction lookOrientation`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `ModelTransform obj`
- `return obj`
- `ModelTransform other`
- `Position position`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ModelTransform clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ModelTransform deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 25)`
- **ctor** `deserialize(buf, offset + 37)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 49 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `hash(new Object[] { this.position, this.bodyOrientation, this.lookOrientation })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.position != null)`
- **ctor** `if(this.bodyOrientation != null)`
- **ctor** `if(this.lookOrientation != null)`
- **ctor** `if(obj instanceof ModelTransform)`
- **method** `public ModelTransform()`
- **method** `public ModelTransform(@Nullable Position position, @Nullable Direction bodyOrientation, @Nullable Direction lookOrientation)`
- **method** `public ModelTransform(@Nonnull ModelTransform other)`
- **method** `new ModelTransform()`
- **method** `new ModelTransform()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(24)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

