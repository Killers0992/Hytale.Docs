# protocol/packets/asseteditor/AssetEditorFetchAutoCompleteData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorFetchAutoCompleteData.java`

## Types

### class `AssetEditorFetchAutoCompleteData`

```java
public class AssetEditorFetchAutoCompleteData implements Packet /* */
```

#### Fields

- `AssetEditorFetchAutoCompleteData copy`
- `return copy`
- `String dataset`  
  _public_
- `int datasetLen`
- `int datasetLen`
- `int datasetOffset`
- `int datasetOffsetSlot`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `AssetEditorFetchAutoCompleteData obj`
- `return obj`
- `AssetEditorFetchAutoCompleteData other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `String query`  
  _public_
- `int queryLen`
- `int queryLen`
- `int queryOffset`
- `int queryOffsetSlot`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `int token`  
  _public_
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `public AssetEditorFetchAutoCompleteData()`
- **method** `public AssetEditorFetchAutoCompleteData(int token, @Nullable String dataset, @Nullable String query)`
- **method** `public AssetEditorFetchAutoCompleteData(@Nonnull AssetEditorFetchAutoCompleteData other)`
- **method** `new AssetEditorFetchAutoCompleteData()`
- **method** `new AssetEditorFetchAutoCompleteData()`
- **method** `AssetEditorFetchAutoCompleteData clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorFetchAutoCompleteData deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for Dataset")`
- **ctor** `error("Offset out of bounds for Dataset")`
- **ctor** `error("Invalid string length for Dataset")`
- **ctor** `error("Dataset exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Dataset")`
- **ctor** `error("Invalid offset for Query")`
- **ctor** `error("Offset out of bounds for Query")`
- **ctor** `error("Invalid string length for Query")`
- **ctor** `error("Query exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Query")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.dataset != null)`
- **ctor** `if(this.query != null)`
- **ctor** `if(datasetOffset < 0)`
- **ctor** `if(datasetLen < 0)`
- **ctor** `if(datasetLen > 4096000)`
- **ctor** `if(queryOffset < 0)`
- **ctor** `if(queryLen < 0)`
- **ctor** `if(queryLen > 4096000)`
- **ctor** `if(obj instanceof AssetEditorFetchAutoCompleteData)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Dataset", datasetLen)`
- **ctor** `negativeLength("Query", queryLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(datasetOffsetSlot, -1)`
- **ctor** `setIntLE(queryOffsetSlot, -1)`
- **ctor** `stringSize(this.dataset)`
- **ctor** `stringSize(this.query)`
- **ctor** `stringTooLong("Dataset", datasetLen, 4096000)`
- **ctor** `stringTooLong("Query", queryLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.token)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.dataset, 4096000)`
- **ctor** `writeVarString(buf, this.query, 4096000)`

