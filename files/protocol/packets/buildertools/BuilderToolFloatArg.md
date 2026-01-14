# protocol/packets/buildertools/BuilderToolFloatArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolFloatArg.java`

## Types

### class `BuilderToolFloatArg`

```java
public class BuilderToolFloatArg
```

#### Fields

- `BuilderToolFloatArg copy`
- `return copy`
- `float defaultValue`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float max`  
  _public_
- `int MAX_SIZE`  
  _final_
- `float min`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BuilderToolFloatArg obj`
- `return obj`
- `BuilderToolFloatArg other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolFloatArg()`
- **method** `public BuilderToolFloatArg(float defaultValue, float min, float max)`
- **method** `public BuilderToolFloatArg(@Nonnull BuilderToolFloatArg other)`
- **method** `new BuilderToolFloatArg()`
- **method** `new BuilderToolFloatArg()`
- **method** `BuilderToolFloatArg clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolFloatArg deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 12 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolFloatArg)`
- **ctor** `return(this.defaultValue == other.defaultValue && this.min == other.min && this.max == other.max)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.defaultValue)`
- **ctor** `writeFloatLE(this.min)`
- **ctor** `writeFloatLE(this.max)`

