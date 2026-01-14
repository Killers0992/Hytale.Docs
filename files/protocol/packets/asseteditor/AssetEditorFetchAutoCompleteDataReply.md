# protocol/packets/asseteditor/AssetEditorFetchAutoCompleteDataReply.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorFetchAutoCompleteDataReply.java`

## Types

### class `AssetEditorFetchAutoCompleteDataReply`

```java
public class AssetEditorFetchAutoCompleteDataReply implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `AssetEditorFetchAutoCompleteDataReply copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `AssetEditorFetchAutoCompleteDataReply obj`
- `return obj`
- `AssetEditorFetchAutoCompleteDataReply other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `String[] results`  
  _public_
- `int resultsCount`
- `< resultsCount`
- `int resultsCount`
- `< resultsCount`
- `int resultsSize`
- `int resultsVarLen`
- `int size`
- `return size`
- `int sl`
- `int strLen`
- `int strLen`
- `int strVarLen`
- `int token`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("Results", resultsCount, 4096000)`
- **ctor** `arrayTooLong("Results", this.results.length, 4096000)`
- **method** `public AssetEditorFetchAutoCompleteDataReply()`
- **method** `public AssetEditorFetchAutoCompleteDataReply(int token, @Nullable String[] results)`
- **method** `public AssetEditorFetchAutoCompleteDataReply(@Nonnull AssetEditorFetchAutoCompleteDataReply other)`
- **method** `new AssetEditorFetchAutoCompleteDataReply()`
- **method** `new AssetEditorFetchAutoCompleteDataReply()`
- **method** `AssetEditorFetchAutoCompleteDataReply clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorFetchAutoCompleteDataReply deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid array count for Results")`
- **ctor** `error("Results exceeds max length 4096000")`
- **ctor** `error("Invalid string length in Results")`
- **ctor** `error("Buffer overflow reading string in Results")`
- **ctor** `for(int i = 0; i < resultsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < resultsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.token)`
- **ctor** `if(this.results != null)`
- **ctor** `if(this.results != null)`
- **ctor** `if(resultsCount < 0)`
- **ctor** `if(resultsCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(obj instanceof AssetEditorFetchAutoCompleteDataReply)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Results", resultsCount)`
- **ctor** `negativeLength("results[" + i + "]", strLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(resultsCount)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("results[" + i + "]", strLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.results.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.token)`
- **ctor** `writeVarString(buf, item, 4096000)`

