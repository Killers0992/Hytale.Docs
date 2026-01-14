# protocol/packets/buildertools/BuilderToolSelectionToolAskForClipboard.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolSelectionToolAskForClipboard.java`

## Types

### class `BuilderToolSelectionToolAskForClipboard`

```java
public class BuilderToolSelectionToolAskForClipboard implements Packet /* */
```

#### Fields

- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BuilderToolSelectionToolAskForClipboard obj`
- `return obj`
- `BuilderToolSelectionToolAskForClipboard other`
- `int PACKET_ID`  
  _final_
- `return true`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `new BuilderToolSelectionToolAskForClipboard()`
- **method** `new BuilderToolSelectionToolAskForClipboard()`
- **method** `BuilderToolSelectionToolAskForClipboard clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolSelectionToolAskForClipboard deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 0 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolSelectionToolAskForClipboard)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_

