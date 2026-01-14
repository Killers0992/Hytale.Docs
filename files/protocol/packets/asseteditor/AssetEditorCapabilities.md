# protocol/packets/asseteditor/AssetEditorCapabilities.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorCapabilities.java`

## Types

### class `AssetEditorCapabilities`

```java
public class AssetEditorCapabilities implements Packet
```

#### Fields

- `boolean canCreateAssetPacks`  
  _public_
- `boolean canDeleteAssetPacks`  
  _public_
- `boolean canDiscardAssets`  
  _public_
- `boolean canEditAssetPacks`  
  _public_
- `boolean canEditAssets`  
  _public_
- `AssetEditorCapabilities copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `AssetEditorCapabilities obj`
- `return obj`
- `AssetEditorCapabilities other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorCapabilities()`
- **method** `public AssetEditorCapabilities(boolean canDiscardAssets, boolean canEditAssets, boolean canCreateAssetPacks, boolean canEditAssetPacks, boolean canDeleteAssetPacks)`
- **method** `public AssetEditorCapabilities(@Nonnull AssetEditorCapabilities other)`
- **method** `new AssetEditorCapabilities()`
- **method** `new AssetEditorCapabilities()`
- **method** `AssetEditorCapabilities clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorCapabilities deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof AssetEditorCapabilities)`
- **ctor** `return(this.canDiscardAssets == other.canDiscardAssets && this.canEditAssets == other.canEditAssets && this.canCreateAssetPacks == other.canCreateAssetPacks && this.canEditAssetPacks == other.canEditAssetPacks && this.canDeleteAssetPacks == other.canDeleteAssetPacks)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.canDiscardAssets ? 1 : 0)`
- **ctor** `writeByte(this.canEditAssets ? 1 : 0)`
- **ctor** `writeByte(this.canCreateAssetPacks ? 1 : 0)`
- **ctor** `writeByte(this.canEditAssetPacks ? 1 : 0)`
- **ctor** `writeByte(this.canDeleteAssetPacks ? 1 : 0)`

