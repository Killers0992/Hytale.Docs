# protocol/packets/asseteditor/AssetEditorFetchJsonAssetWithParentsReply.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorFetchJsonAssetWithParentsReply.java`

## Types

### class `AssetEditorFetchJsonAssetWithParentsReply`

```java
public class AssetEditorFetchJsonAssetWithParentsReply implements Packet /* */
```

#### Fields

- `String> assets`
- `int assetsCount`
- `< assetsCount`
- `int assetsCount`
- `< assetsCount`
- `int assetsSize`
- `AssetEditorFetchJsonAssetWithParentsReply copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `AssetPath key`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `AssetEditorFetchJsonAssetWithParentsReply obj`
- `return obj`
- `AssetEditorFetchJsonAssetWithParentsReply other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `int token`  
  _public_
- `return true`
- `String val`
- `int valLen`
- `int valueLen`
- `int valVarLen`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorFetchJsonAssetWithParentsReply()`
- **method** `public AssetEditorFetchJsonAssetWithParentsReply(int token, @Nullable Map<AssetPath, String> assets)`
- **method** `public AssetEditorFetchJsonAssetWithParentsReply(@Nonnull AssetEditorFetchJsonAssetWithParentsReply other)`
- **method** `new AssetEditorFetchJsonAssetWithParentsReply()`
- **method** `new AssetEditorFetchJsonAssetWithParentsReply()`
- **method** `AssetEditorFetchJsonAssetWithParentsReply clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorFetchJsonAssetWithParentsReply deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("Assets", assetsCount, 4096000)`
- **ctor** `duplicateKey("assets", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid dictionary count for Assets")`
- **ctor** `error("Assets exceeds max length 4096000")`
- **ctor** `error("Invalid string length for value")`
- **ctor** `error("value exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `for(int i = 0; i < assetsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < assetsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.assets != null)`
- **ctor** `if(this.assets != null)`
- **ctor** `if(assetsCount < 0)`
- **ctor** `if(assetsCount > 4096000)`
- **ctor** `if(valueLen < 0)`
- **ctor** `if(valueLen > 4096000)`
- **ctor** `if(obj instanceof AssetEditorFetchJsonAssetWithParentsReply)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Assets", assetsCount)`
- **ctor** `negativeLength("val", valLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(assetsCount)`
- **ctor** `stringTooLong("val", valLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.token)`

