# protocol/packets/asseteditor/AssetEditorSubscribeModifiedAssetsChanges.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorSubscribeModifiedAssetsChanges.java`

## Types

### class `AssetEditorSubscribeModifiedAssetsChanges`

```java
public class AssetEditorSubscribeModifiedAssetsChanges implements Packet /* */
```

#### Fields

- `AssetEditorSubscribeModifiedAssetsChanges copy`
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
- `AssetEditorSubscribeModifiedAssetsChanges obj`
- `return obj`
- `AssetEditorSubscribeModifiedAssetsChanges other`
- `int PACKET_ID`  
  _final_
- `boolean subscribe`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorSubscribeModifiedAssetsChanges()`
- **method** `public AssetEditorSubscribeModifiedAssetsChanges(boolean subscribe)`
- **method** `public AssetEditorSubscribeModifiedAssetsChanges(@Nonnull AssetEditorSubscribeModifiedAssetsChanges other)`
- **method** `new AssetEditorSubscribeModifiedAssetsChanges()`
- **method** `new AssetEditorSubscribeModifiedAssetsChanges()`
- **method** `AssetEditorSubscribeModifiedAssetsChanges clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorSubscribeModifiedAssetsChanges deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof AssetEditorSubscribeModifiedAssetsChanges)`
- **ctor** `return(this.subscribe == other.subscribe)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.subscribe ? 1 : 0)`

