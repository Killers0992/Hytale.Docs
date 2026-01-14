# protocol/packets/asseteditor/AssetEditorFetchAssetReply.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorFetchAssetReply.java`

## Types

### class `AssetEditorFetchAssetReply`

```java
public class AssetEditorFetchAssetReply implements Packet
```

#### Fields

- `int arrLen`
- `byte[] contents`  
  _public_
- `int contentsCount`
- `< contentsCount`
- `int contentsCount`
- `int contentsVarLen`
- `AssetEditorFetchAssetReply copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `AssetEditorFetchAssetReply obj`
- `return obj`
- `AssetEditorFetchAssetReply other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `int token`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("Contents", contentsCount, 4096000)`
- **ctor** `arrayTooLong("Contents", this.contents.length, 4096000)`
- **method** `public AssetEditorFetchAssetReply()`
- **method** `public AssetEditorFetchAssetReply(int token, @Nullable byte[] contents)`
- **method** `public AssetEditorFetchAssetReply(@Nonnull AssetEditorFetchAssetReply other)`
- **method** `new AssetEditorFetchAssetReply()`
- **method** `new AssetEditorFetchAssetReply()`
- **method** `AssetEditorFetchAssetReply clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorFetchAssetReply deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid array count for Contents")`
- **ctor** `error("Contents exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Contents")`
- **ctor** `for(int i = 0; i < contentsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(pos + i * 1)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.token)`
- **ctor** `hashCode(this.contents)`
- **ctor** `if(this.contents != null)`
- **ctor** `if(contentsCount < 0)`
- **ctor** `if(contentsCount > 4096000)`
- **ctor** `if(obj instanceof AssetEditorFetchAssetReply)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Contents", contentsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(contentsCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.contents.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`
- **ctor** `writeIntLE(this.token)`

