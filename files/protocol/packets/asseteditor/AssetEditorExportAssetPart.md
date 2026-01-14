# protocol/packets/asseteditor/AssetEditorExportAssetPart.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorExportAssetPart.java`

## Types

### class `AssetEditorExportAssetPart`

```java
public class AssetEditorExportAssetPart implements Packet
```

#### Fields

- `int arrLen`
- `AssetEditorExportAssetPart copy`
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
- `AssetEditorExportAssetPart obj`
- `return obj`
- `AssetEditorExportAssetPart other`
- `int PACKET_ID`  
  _final_
- `byte[] part`  
  _public_
- `int partCount`
- `< partCount`
- `int partCount`
- `int partVarLen`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("Part", partCount, 4096000)`
- **ctor** `arrayTooLong("Part", this.part.length, 4096000)`
- **method** `public AssetEditorExportAssetPart()`
- **method** `public AssetEditorExportAssetPart(@Nullable byte[] part)`
- **method** `public AssetEditorExportAssetPart(@Nonnull AssetEditorExportAssetPart other)`
- **method** `new AssetEditorExportAssetPart()`
- **method** `new AssetEditorExportAssetPart()`
- **method** `AssetEditorExportAssetPart clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorExportAssetPart deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.part, other.part)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for Part")`
- **ctor** `error("Part exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Part")`
- **ctor** `for(int i = 0; i < partCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(pos + i * 1)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.part)`
- **ctor** `if(this.part != null)`
- **ctor** `if(partCount < 0)`
- **ctor** `if(partCount > 4096000)`
- **ctor** `if(obj instanceof AssetEditorExportAssetPart)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Part", partCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(partCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.part.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`

