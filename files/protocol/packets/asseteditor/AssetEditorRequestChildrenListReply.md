# protocol/packets/asseteditor/AssetEditorRequestChildrenListReply.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorRequestChildrenListReply.java`

## Types

### class `AssetEditorRequestChildrenListReply`

```java
public class AssetEditorRequestChildrenListReply implements Packet /* */
```

#### Fields

- `int arrLen`
- `< arrLen`
- `String[] childrenIds`  
  _public_
- `int childrenIdsCount`
- `< childrenIdsCount`
- `int childrenIdsCount`
- `< childrenIdsCount`
- `int childrenIdsOffset`
- `int childrenIdsOffsetSlot`
- `int childrenIdsSize`
- `AssetEditorRequestChildrenListReply copy`
- `return copy`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `AssetEditorRequestChildrenListReply obj`
- `return obj`
- `AssetEditorRequestChildrenListReply other`
- `int PACKET_ID`  
  _final_
- `AssetPath path`  
  _public_
- `int pathOffset`
- `int pathOffsetSlot`
- `ValidationResult pathResult`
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
- `int strVarLen`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("ChildrenIds", childrenIdsCount, 4096000)`
- **ctor** `arrayTooLong("ChildrenIds", this.childrenIds.length, 4096000)`
- **method** `public AssetEditorRequestChildrenListReply()`
- **method** `public AssetEditorRequestChildrenListReply(@Nullable AssetPath path, @Nullable String[] childrenIds)`
- **method** `public AssetEditorRequestChildrenListReply(@Nonnull AssetEditorRequestChildrenListReply other)`
- **method** `new AssetEditorRequestChildrenListReply()`
- **method** `new AssetEditorRequestChildrenListReply()`
- **method** `AssetEditorRequestChildrenListReply clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `AssetEditorRequestChildrenListReply deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for Path")`
- **ctor** `error("Offset out of bounds for Path")`
- **ctor** `error("Invalid offset for ChildrenIds")`
- **ctor** `error("Offset out of bounds for ChildrenIds")`
- **ctor** `error("Invalid array count for ChildrenIds")`
- **ctor** `error("ChildrenIds exceeds max length 4096000")`
- **ctor** `error("Invalid string length in ChildrenIds")`
- **ctor** `error("Buffer overflow reading string in ChildrenIds")`
- **ctor** `for(int i = 0; i < childrenIdsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < childrenIdsCount; i++)`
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
- **ctor** `hashCode(this.path)`
- **ctor** `if(this.path != null)`
- **ctor** `if(this.childrenIds != null)`
- **ctor** `if(this.childrenIds != null)`
- **ctor** `if(pathOffset < 0)`
- **ctor** `if(childrenIdsOffset < 0)`
- **ctor** `if(childrenIdsCount < 0)`
- **ctor** `if(childrenIdsCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(obj instanceof AssetEditorRequestChildrenListReply)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ChildrenIds", childrenIdsCount)`
- **ctor** `negativeLength("childrenIds[" + i + "]", strLen)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, elemPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(pathOffsetSlot, -1)`
- **ctor** `setIntLE(childrenIdsOffsetSlot, -1)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("childrenIds[" + i + "]", strLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.childrenIds.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, item, 4096000)`

