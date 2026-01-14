# protocol/packets/asseteditor/AssetEditorSetupAssetTypes.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorSetupAssetTypes.java`

## Types

### class `AssetEditorSetupAssetTypes`

```java
public class AssetEditorSetupAssetTypes implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `AssetEditorAssetType[] assetTypes`  
  _public_
- `int assetTypesCount`
- `< assetTypesCount`
- `int assetTypesCount`
- `< assetTypesCount`
- `int assetTypesSize`
- `int assetTypesVarLen`
- `AssetEditorSetupAssetTypes copy`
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
- `AssetEditorSetupAssetTypes obj`
- `return obj`
- `AssetEditorSetupAssetTypes other`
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

- **ctor** `arrayTooLong("AssetTypes", assetTypesCount, 4096000)`
- **ctor** `arrayTooLong("AssetTypes", this.assetTypes.length, 4096000)`
- **method** `public AssetEditorSetupAssetTypes()`
- **method** `public AssetEditorSetupAssetTypes(@Nullable AssetEditorAssetType[] assetTypes)`
- **method** `public AssetEditorSetupAssetTypes(@Nonnull AssetEditorSetupAssetTypes other)`
- **method** `new AssetEditorSetupAssetTypes()`
- **method** `new AssetEditorSetupAssetTypes()`
- **method** `AssetEditorSetupAssetTypes clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `AssetEditorSetupAssetTypes deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for AssetTypes")`
- **ctor** `error("AssetTypes exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < assetTypesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < assetTypesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.assetTypes != null)`
- **ctor** `if(this.assetTypes != null)`
- **ctor** `if(assetTypesCount < 0)`
- **ctor** `if(assetTypesCount > 4096000)`
- **ctor** `if(obj instanceof AssetEditorSetupAssetTypes)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("AssetTypes", assetTypesCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(assetTypesCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.assetTypes.length)`
- **ctor** `writeByte(nullBits)`

