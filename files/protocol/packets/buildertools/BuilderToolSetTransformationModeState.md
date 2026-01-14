# protocol/packets/buildertools/BuilderToolSetTransformationModeState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolSetTransformationModeState.java`

## Types

### class `BuilderToolSetTransformationModeState`

```java
public class BuilderToolSetTransformationModeState implements Packet /* */
```

#### Fields

- `BuilderToolSetTransformationModeState copy`
- `return copy`
- `boolean enabled`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BuilderToolSetTransformationModeState obj`
- `return obj`
- `BuilderToolSetTransformationModeState other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolSetTransformationModeState()`
- **method** `public BuilderToolSetTransformationModeState(boolean enabled)`
- **method** `public BuilderToolSetTransformationModeState(@Nonnull BuilderToolSetTransformationModeState other)`
- **method** `new BuilderToolSetTransformationModeState()`
- **method** `new BuilderToolSetTransformationModeState()`
- **method** `BuilderToolSetTransformationModeState clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolSetTransformationModeState deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolSetTransformationModeState)`
- **ctor** `return(this.enabled == other.enabled)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.enabled ? 1 : 0)`

