# protocol/packets/buildertools/BuilderToolIntArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolIntArg.java`

## Types

### class `BuilderToolIntArg`

```java
public class BuilderToolIntArg
```

#### Fields

- `BuilderToolIntArg copy`
- `return copy`
- `int defaultValue`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int max`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int min`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BuilderToolIntArg obj`
- `return obj`
- `BuilderToolIntArg other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolIntArg()`
- **method** `public BuilderToolIntArg(int defaultValue, int min, int max)`
- **method** `public BuilderToolIntArg(@Nonnull BuilderToolIntArg other)`
- **method** `new BuilderToolIntArg()`
- **method** `new BuilderToolIntArg()`
- **method** `BuilderToolIntArg clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolIntArg deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 12 bytes")`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolIntArg)`
- **ctor** `return(this.defaultValue == other.defaultValue && this.min == other.min && this.max == other.max)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.defaultValue)`
- **ctor** `writeIntLE(this.min)`
- **ctor** `writeIntLE(this.max)`

