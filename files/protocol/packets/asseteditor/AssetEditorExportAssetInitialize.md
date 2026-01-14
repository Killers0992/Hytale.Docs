# protocol/packets/asseteditor/AssetEditorExportAssetInitialize.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorExportAssetInitialize.java`

## Types

### class `AssetEditorExportAssetInitialize`

```java
public class AssetEditorExportAssetInitialize implements Packet
```

#### Fields

- `AssetEditorAsset asset`  
  _public_
- `int assetOffset`
- `int assetOffsetSlot`
- `ValidationResult assetResult`
- `AssetEditorExportAssetInitialize copy`
- `return copy`
- `boolean failed`  
  _public_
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
- `AssetEditorExportAssetInitialize obj`
- `return obj`
- `AssetPath oldPath`  
  _public_
- `int oldPathOffset`
- `int oldPathOffsetSlot`
- `ValidationResult oldPathResult`
- `AssetEditorExportAssetInitialize other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int size`  
  _public_
- `int size`
- `return size`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `public AssetEditorExportAssetInitialize()`
- **method** `public AssetEditorExportAssetInitialize(@Nullable AssetEditorAsset asset, @Nullable AssetPath oldPath, int size, boolean failed)`
- **method** `public AssetEditorExportAssetInitialize(@Nonnull AssetEditorExportAssetInitialize other)`
- **method** `new AssetEditorExportAssetInitialize()`
- **method** `new AssetEditorExportAssetInitialize()`
- **method** `AssetEditorExportAssetInitialize clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `AssetEditorExportAssetInitialize deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 14 bytes")`
- **ctor** `error("Invalid offset for Asset")`
- **ctor** `error("Offset out of bounds for Asset")`
- **ctor** `error("Invalid offset for OldPath")`
- **ctor** `error("Offset out of bounds for OldPath")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.asset != null)`
- **ctor** `if(this.oldPath != null)`
- **ctor** `if(assetOffset < 0)`
- **ctor** `if(oldPathOffset < 0)`
- **ctor** `if(obj instanceof AssetEditorExportAssetInitialize)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(assetOffsetSlot, -1)`
- **ctor** `setIntLE(oldPathOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.failed ? 1 : 0)`
- **ctor** `writeIntLE(this.size)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

