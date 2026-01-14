# protocol/packets/asseteditor/AssetEditorRequestDatasetReply.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorRequestDatasetReply.java`

## Types

### class `AssetEditorRequestDatasetReply`

```java
public class AssetEditorRequestDatasetReply implements Packet /* */
```

#### Fields

- `int arrLen`
- `< arrLen`
- `AssetEditorRequestDatasetReply copy`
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
- `String[] ids`  
  _public_
- `int idsCount`
- `< idsCount`
- `int idsCount`
- `< idsCount`
- `int idsOffset`
- `int idsOffsetSlot`
- `int idsSize`
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `String name`  
  _public_
- `int nameLen`
- `int nameLen`
- `int nameOffset`
- `int nameOffsetSlot`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `AssetEditorRequestDatasetReply obj`
- `return obj`
- `AssetEditorRequestDatasetReply other`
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
- `int sl`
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

- **ctor** `arrayTooLong("Ids", idsCount, 4096000)`
- **ctor** `arrayTooLong("Ids", this.ids.length, 4096000)`
- **method** `public AssetEditorRequestDatasetReply()`
- **method** `public AssetEditorRequestDatasetReply(@Nullable String name, @Nullable String[] ids)`
- **method** `public AssetEditorRequestDatasetReply(@Nonnull AssetEditorRequestDatasetReply other)`
- **method** `new AssetEditorRequestDatasetReply()`
- **method** `new AssetEditorRequestDatasetReply()`
- **method** `AssetEditorRequestDatasetReply clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorRequestDatasetReply deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for Name")`
- **ctor** `error("Offset out of bounds for Name")`
- **ctor** `error("Invalid string length for Name")`
- **ctor** `error("Name exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Name")`
- **ctor** `error("Invalid offset for Ids")`
- **ctor** `error("Offset out of bounds for Ids")`
- **ctor** `error("Invalid array count for Ids")`
- **ctor** `error("Ids exceeds max length 4096000")`
- **ctor** `error("Invalid string length in Ids")`
- **ctor** `error("Buffer overflow reading string in Ids")`
- **ctor** `for(int i = 0; i < idsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < idsCount; i++)`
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
- **ctor** `hashCode(this.name)`
- **ctor** `if(this.name != null)`
- **ctor** `if(this.ids != null)`
- **ctor** `if(this.ids != null)`
- **ctor** `if(nameOffset < 0)`
- **ctor** `if(nameLen < 0)`
- **ctor** `if(nameLen > 4096000)`
- **ctor** `if(idsOffset < 0)`
- **ctor** `if(idsCount < 0)`
- **ctor** `if(idsCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(obj instanceof AssetEditorRequestDatasetReply)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Name", nameLen)`
- **ctor** `negativeLength("Ids", idsCount)`
- **ctor** `negativeLength("ids[" + i + "]", strLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, elemPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(nameOffsetSlot, -1)`
- **ctor** `setIntLE(idsOffsetSlot, -1)`
- **ctor** `stringSize(this.name)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("Name", nameLen, 4096000)`
- **ctor** `stringTooLong("ids[" + i + "]", strLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.ids.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.name, 4096000)`
- **ctor** `writeVarString(buf, item, 4096000)`

