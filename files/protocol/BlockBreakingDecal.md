# protocol/BlockBreakingDecal.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BlockBreakingDecal.java`

## Types

### class `BlockBreakingDecal`

```java
public class BlockBreakingDecal
```

#### Fields

- `int arrLen`
- `< arrLen`
- `BlockBreakingDecal copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `BlockBreakingDecal obj`
- `return obj`
- `BlockBreakingDecal other`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `String[] stageTextures`  
  _public_
- `int stageTexturesCount`
- `< stageTexturesCount`
- `int stageTexturesCount`
- `< stageTexturesCount`
- `int stageTexturesSize`
- `int stageTexturesVarLen`
- `int strLen`
- `int strLen`
- `int strVarLen`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("StageTextures", stageTexturesCount, 4096000)`
- **ctor** `arrayTooLong("StageTextures", this.stageTextures.length, 4096000)`
- **method** `public BlockBreakingDecal()`
- **method** `public BlockBreakingDecal(@Nullable String[] stageTextures)`
- **method** `public BlockBreakingDecal(@Nonnull BlockBreakingDecal other)`
- **method** `new BlockBreakingDecal()`
- **method** `new BlockBreakingDecal()`
- **method** `BlockBreakingDecal clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BlockBreakingDecal deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for StageTextures")`
- **ctor** `error("StageTextures exceeds max length 4096000")`
- **ctor** `error("Invalid string length in StageTextures")`
- **ctor** `error("Buffer overflow reading string in StageTextures")`
- **ctor** `for(int i = 0; i < stageTexturesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < stageTexturesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.stageTextures != null)`
- **ctor** `if(this.stageTextures != null)`
- **ctor** `if(stageTexturesCount < 0)`
- **ctor** `if(stageTexturesCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(obj instanceof BlockBreakingDecal)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("StageTextures", stageTexturesCount)`
- **ctor** `negativeLength("stageTextures[" + i + "]", strLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(stageTexturesCount)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("stageTextures[" + i + "]", strLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.stageTextures.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, item, 4096000)`

