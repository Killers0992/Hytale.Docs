# protocol/packets/buildertools/BuilderToolBrushOriginArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolBrushOriginArg.java`

## Types

### class `BuilderToolBrushOriginArg`

```java
public class BuilderToolBrushOriginArg
```

#### Fields

- `BuilderToolBrushOriginArg copy`
- `return copy`
- `BrushOrigin defaultValue`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BuilderToolBrushOriginArg obj`
- `return obj`
- `BuilderToolBrushOriginArg other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolBrushOriginArg(@Nonnull BrushOrigin defaultValue)`
- **method** `public BuilderToolBrushOriginArg(@Nonnull BuilderToolBrushOriginArg other)`
- **method** `new BuilderToolBrushOriginArg()`
- **method** `new BuilderToolBrushOriginArg()`
- **method** `public BuilderToolBrushOriginArg()`
- **method** `BuilderToolBrushOriginArg clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolBrushOriginArg deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.defaultValue, other.defaultValue)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `hash(new Object[] { this.defaultValue })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolBrushOriginArg)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_

