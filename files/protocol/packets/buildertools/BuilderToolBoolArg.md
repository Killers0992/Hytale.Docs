# protocol/packets/buildertools/BuilderToolBoolArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolBoolArg.java`

## Types

### class `BuilderToolBoolArg`

```java
public class BuilderToolBoolArg
```

#### Fields

- `BuilderToolBoolArg copy`
- `return copy`
- `boolean defaultValue`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BuilderToolBoolArg obj`
- `return obj`
- `BuilderToolBoolArg other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolBoolArg()`
- **method** `public BuilderToolBoolArg(boolean defaultValue)`
- **method** `public BuilderToolBoolArg(@Nonnull BuilderToolBoolArg other)`
- **method** `new BuilderToolBoolArg()`
- **method** `new BuilderToolBoolArg()`
- **method** `BuilderToolBoolArg clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolBoolArg deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolBoolArg)`
- **ctor** `return(this.defaultValue == other.defaultValue)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.defaultValue ? 1 : 0)`

