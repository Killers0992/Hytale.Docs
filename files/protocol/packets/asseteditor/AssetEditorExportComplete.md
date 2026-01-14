# protocol/packets/asseteditor/AssetEditorExportComplete.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorExportComplete.java`

## Types

### class `AssetEditorExportComplete`

```java
public class AssetEditorExportComplete implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `TimestampedAssetReference[] assets`  
  _public_
- `int assetsCount`
- `< assetsCount`
- `int assetsCount`
- `< assetsCount`
- `int assetsSize`
- `int assetsVarLen`
- `AssetEditorExportComplete copy`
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
- `AssetEditorExportComplete obj`
- `return obj`
- `AssetEditorExportComplete other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `ValidationResult structResult`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("Assets", assetsCount, 4096000)`
- **ctor** `arrayTooLong("Assets", this.assets.length, 4096000)`
- **method** `public AssetEditorExportComplete()`
- **method** `public AssetEditorExportComplete(@Nullable TimestampedAssetReference[] assets)`
- **method** `public AssetEditorExportComplete(@Nonnull AssetEditorExportComplete other)`
- **method** `new AssetEditorExportComplete()`
- **method** `new AssetEditorExportComplete()`
- **method** `AssetEditorExportComplete clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `AssetEditorExportComplete deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for Assets")`
- **ctor** `error("Assets exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < assetsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < assetsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.assets != null)`
- **ctor** `if(this.assets != null)`
- **ctor** `if(assetsCount < 0)`
- **ctor** `if(assetsCount > 4096000)`
- **ctor** `if(obj instanceof AssetEditorExportComplete)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Assets", assetsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(assetsCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.assets.length)`
- **ctor** `writeByte(nullBits)`

