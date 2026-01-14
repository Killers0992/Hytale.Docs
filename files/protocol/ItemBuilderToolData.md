# protocol/ItemBuilderToolData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemBuilderToolData.java`

## Types

### class `ItemBuilderToolData`

```java
public class ItemBuilderToolData
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `ItemBuilderToolData copy`
- `return copy`
- `int elemPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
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
- `ItemBuilderToolData obj`
- `return obj`
- `ItemBuilderToolData other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `int strLen`
- `int strLen`
- `ValidationResult structResult`
- `int strVarLen`
- `BuilderToolState[] tools`  
  _public_
- `int toolsCount`
- `< toolsCount`
- `int toolsCount`
- `< toolsCount`
- `int toolsOffset`
- `int toolsOffsetSlot`
- `int toolsSize`
- `return true`
- `String[] ui`  
  _public_
- `int uiCount`
- `< uiCount`
- `int uiCount`
- `< uiCount`
- `int uiOffset`
- `int uiOffsetSlot`
- `int uiSize`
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

- **ctor** `arrayTooLong("Ui", uiCount, 4096000)`
- **ctor** `arrayTooLong("Tools", toolsCount, 4096000)`
- **ctor** `arrayTooLong("Ui", this.ui.length, 4096000)`
- **ctor** `arrayTooLong("Tools", this.tools.length, 4096000)`
- **method** `ItemBuilderToolData clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `ItemBuilderToolData deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for Ui")`
- **ctor** `error("Offset out of bounds for Ui")`
- **ctor** `error("Invalid array count for Ui")`
- **ctor** `error("Ui exceeds max length 4096000")`
- **ctor** `error("Invalid string length in Ui")`
- **ctor** `error("Buffer overflow reading string in Ui")`
- **ctor** `error("Invalid offset for Tools")`
- **ctor** `error("Offset out of bounds for Tools")`
- **ctor** `error("Invalid array count for Tools")`
- **ctor** `error("Tools exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < uiCount; i++)`
- **ctor** `for(int i = 0; i < toolsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < uiCount; i++)`
- **ctor** `for(int i = 0; i < toolsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.ui != null)`
- **ctor** `if(this.tools != null)`
- **ctor** `if(this.ui != null)`
- **ctor** `if(this.tools != null)`
- **ctor** `if(uiOffset < 0)`
- **ctor** `if(uiCount < 0)`
- **ctor** `if(uiCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(toolsOffset < 0)`
- **ctor** `if(toolsCount < 0)`
- **ctor** `if(toolsCount > 4096000)`
- **ctor** `if(obj instanceof ItemBuilderToolData)`
- **method** `public ItemBuilderToolData()`
- **method** `public ItemBuilderToolData(@Nullable String[] ui, @Nullable BuilderToolState[] tools)`
- **method** `public ItemBuilderToolData(@Nonnull ItemBuilderToolData other)`
- **method** `new ItemBuilderToolData()`
- **method** `new ItemBuilderToolData()`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Ui", uiCount)`
- **ctor** `negativeLength("ui[" + i + "]", strLen)`
- **ctor** `negativeLength("Tools", toolsCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, elemPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(uiOffsetSlot, -1)`
- **ctor** `setIntLE(toolsOffsetSlot, -1)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("ui[" + i + "]", strLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.ui.length)`
- **ctor** `write(buf, this.tools.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, item, 4096000)`

