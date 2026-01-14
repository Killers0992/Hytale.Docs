# protocol/packets/asseteditor/AssetEditorModifiedAssetsCount.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorModifiedAssetsCount.java`

## Types

### class `AssetEditorModifiedAssetsCount`

```java
public class AssetEditorModifiedAssetsCount implements Packet /* */
```

#### Fields

- `AssetEditorModifiedAssetsCount copy`
- `return copy`
- `int count`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `AssetEditorModifiedAssetsCount obj`
- `return obj`
- `AssetEditorModifiedAssetsCount other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorModifiedAssetsCount()`
- **method** `public AssetEditorModifiedAssetsCount(int count)`
- **method** `public AssetEditorModifiedAssetsCount(@Nonnull AssetEditorModifiedAssetsCount other)`
- **method** `new AssetEditorModifiedAssetsCount()`
- **method** `new AssetEditorModifiedAssetsCount()`
- **method** `AssetEditorModifiedAssetsCount clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorModifiedAssetsCount deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof AssetEditorModifiedAssetsCount)`
- **ctor** `return(this.count == other.count)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.count)`

