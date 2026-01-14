# protocol/packets/buildertools/BuilderToolGeneralAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolGeneralAction.java`

## Types

### class `BuilderToolGeneralAction`

```java
public class BuilderToolGeneralAction implements Packet /* */
```

#### Fields

- `BuilderToolAction action`  
  _public_
- `BuilderToolGeneralAction copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BuilderToolGeneralAction obj`
- `return obj`
- `BuilderToolGeneralAction other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolGeneralAction(@Nonnull BuilderToolAction action)`
- **method** `public BuilderToolGeneralAction(@Nonnull BuilderToolGeneralAction other)`
- **method** `new BuilderToolGeneralAction()`
- **method** `new BuilderToolGeneralAction()`
- **method** `public BuilderToolGeneralAction()`
- **method** `BuilderToolGeneralAction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolGeneralAction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.action, other.action)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.action })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolGeneralAction)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_

