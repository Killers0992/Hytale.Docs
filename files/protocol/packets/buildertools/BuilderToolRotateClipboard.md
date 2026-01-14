# protocol/packets/buildertools/BuilderToolRotateClipboard.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolRotateClipboard.java`

## Types

### class `BuilderToolRotateClipboard`

```java
public class BuilderToolRotateClipboard implements Packet /* */
```

#### Fields

- `int angle`  
  _public_
- `Axis axis`  
  _public_
- `BuilderToolRotateClipboard copy`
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
- `BuilderToolRotateClipboard obj`
- `return obj`
- `BuilderToolRotateClipboard other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolRotateClipboard(int angle, @Nonnull Axis axis)`
- **method** `public BuilderToolRotateClipboard(@Nonnull BuilderToolRotateClipboard other)`
- **method** `new BuilderToolRotateClipboard()`
- **method** `new BuilderToolRotateClipboard()`
- **method** `public BuilderToolRotateClipboard()`
- **method** `BuilderToolRotateClipboard clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolRotateClipboard deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolRotateClipboard)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.angle)`

