# protocol/packets/buildertools/BuilderToolSelectionToolReplyWithClipboard.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolSelectionToolReplyWithClipboard.java`

## Types

### class `BuilderToolSelectionToolReplyWithClipboard`

```java
public class BuilderToolSelectionToolReplyWithClipboard implements Packet /* */
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `BlockChange[] blocksChange`  
  _public_
- `int blocksChangeCount`
- `< blocksChangeCount`
- `int blocksChangeCount`
- `int blocksChangeOffset`
- `int blocksChangeOffsetSlot`
- `BuilderToolSelectionToolReplyWithClipboard copy`
- `return copy`
- `int elemPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `FluidChange[] fluidsChange`  
  _public_
- `int fluidsChangeCount`
- `< fluidsChangeCount`
- `int fluidsChangeCount`
- `int fluidsChangeOffset`
- `int fluidsChangeOffsetSlot`
- `int i`
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `BuilderToolSelectionToolReplyWithClipboard obj`
- `return obj`
- `BuilderToolSelectionToolReplyWithClipboard other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("BlocksChange", blocksChangeCount, 4096000)`
- **ctor** `arrayTooLong("FluidsChange", fluidsChangeCount, 4096000)`
- **ctor** `arrayTooLong("BlocksChange", this.blocksChange.length, 4096000)`
- **ctor** `arrayTooLong("FluidsChange", this.fluidsChange.length, 4096000)`
- **method** `public BuilderToolSelectionToolReplyWithClipboard()`
- **method** `public BuilderToolSelectionToolReplyWithClipboard(@Nullable BlockChange[] blocksChange, @Nullable FluidChange[] fluidsChange)`
- **method** `public BuilderToolSelectionToolReplyWithClipboard(@Nonnull BuilderToolSelectionToolReplyWithClipboard other)`
- **method** `new BuilderToolSelectionToolReplyWithClipboard()`
- **method** `new BuilderToolSelectionToolReplyWithClipboard()`
- **method** `BuilderToolSelectionToolReplyWithClipboard clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolSelectionToolReplyWithClipboard deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for BlocksChange")`
- **ctor** `error("Offset out of bounds for BlocksChange")`
- **ctor** `error("Invalid array count for BlocksChange")`
- **ctor** `error("BlocksChange exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading BlocksChange")`
- **ctor** `error("Invalid offset for FluidsChange")`
- **ctor** `error("Offset out of bounds for FluidsChange")`
- **ctor** `error("Invalid array count for FluidsChange")`
- **ctor** `error("FluidsChange exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading FluidsChange")`
- **ctor** `for(int i = 0; i < blocksChangeCount; i++)`
- **ctor** `for(int i = 0; i < fluidsChangeCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.blocksChange != null)`
- **ctor** `if(this.fluidsChange != null)`
- **ctor** `if(blocksChangeOffset < 0)`
- **ctor** `if(blocksChangeCount < 0)`
- **ctor** `if(blocksChangeCount > 4096000)`
- **ctor** `if(fluidsChangeOffset < 0)`
- **ctor** `if(fluidsChangeCount < 0)`
- **ctor** `if(fluidsChangeCount > 4096000)`
- **ctor** `if(obj instanceof BuilderToolSelectionToolReplyWithClipboard)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("BlocksChange", blocksChangeCount)`
- **ctor** `negativeLength("FluidsChange", fluidsChangeCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(blocksChangeOffsetSlot, -1)`
- **ctor** `setIntLE(fluidsChangeOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.blocksChange.length)`
- **ctor** `write(buf, this.fluidsChange.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

