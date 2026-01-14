# protocol/packets/buildertools/BuilderToolBrushAxisArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolBrushAxisArg.java`

## Types

### class `BuilderToolBrushAxisArg`

```java
public class BuilderToolBrushAxisArg
```

#### Fields

- `BuilderToolBrushAxisArg copy`
- `return copy`
- `BrushAxis defaultValue`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BuilderToolBrushAxisArg obj`
- `return obj`
- `BuilderToolBrushAxisArg other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolBrushAxisArg(@Nonnull BrushAxis defaultValue)`
- **method** `public BuilderToolBrushAxisArg(@Nonnull BuilderToolBrushAxisArg other)`
- **method** `new BuilderToolBrushAxisArg()`
- **method** `new BuilderToolBrushAxisArg()`
- **method** `public BuilderToolBrushAxisArg()`
- **method** `BuilderToolBrushAxisArg clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolBrushAxisArg deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.defaultValue, other.defaultValue)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `hash(new Object[] { this.defaultValue })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolBrushAxisArg)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_

