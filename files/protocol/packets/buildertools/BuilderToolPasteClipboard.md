# protocol/packets/buildertools/BuilderToolPasteClipboard.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolPasteClipboard.java`

## Types

### class `BuilderToolPasteClipboard`

```java
public class BuilderToolPasteClipboard implements Packet /* */
```

#### Fields

- `BuilderToolPasteClipboard copy`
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
- `BuilderToolPasteClipboard obj`
- `return obj`
- `BuilderToolPasteClipboard other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int x`  
  _public_
- `int y`  
  _public_
- `int z`  
  _public_

#### Methods / Constructors

- **method** `public BuilderToolPasteClipboard()`
- **method** `public BuilderToolPasteClipboard(int x, int y, int z)`
- **method** `public BuilderToolPasteClipboard(@Nonnull BuilderToolPasteClipboard other)`
- **method** `new BuilderToolPasteClipboard()`
- **method** `new BuilderToolPasteClipboard()`
- **method** `BuilderToolPasteClipboard clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolPasteClipboard deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 12 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolPasteClipboard)`
- **ctor** `return(this.x == other.x && this.y == other.y && this.z == other.z)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.y)`
- **ctor** `writeIntLE(this.z)`

