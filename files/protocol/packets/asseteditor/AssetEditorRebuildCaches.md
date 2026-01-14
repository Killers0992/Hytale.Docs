# protocol/packets/asseteditor/AssetEditorRebuildCaches.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorRebuildCaches.java`

## Types

### class `AssetEditorRebuildCaches`

```java
public class AssetEditorRebuildCaches implements Packet
```

#### Fields

- `boolean blockTextures`  
  _public_
- `AssetEditorRebuildCaches copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `boolean itemIcons`  
  _public_
- `boolean mapGeometry`  
  _public_
- `int MAX_SIZE`  
  _final_
- `boolean models`  
  _public_
- `boolean modelTextures`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `AssetEditorRebuildCaches obj`
- `return obj`
- `AssetEditorRebuildCaches other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorRebuildCaches()`
- **method** `public AssetEditorRebuildCaches(boolean blockTextures, boolean models, boolean modelTextures, boolean mapGeometry, boolean itemIcons)`
- **method** `public AssetEditorRebuildCaches(@Nonnull AssetEditorRebuildCaches other)`
- **method** `new AssetEditorRebuildCaches()`
- **method** `new AssetEditorRebuildCaches()`
- **method** `AssetEditorRebuildCaches clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorRebuildCaches deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof AssetEditorRebuildCaches)`
- **ctor** `return(this.blockTextures == other.blockTextures && this.models == other.models && this.modelTextures == other.modelTextures && this.mapGeometry == other.mapGeometry && this.itemIcons == other.itemIcons)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.blockTextures ? 1 : 0)`
- **ctor** `writeByte(this.models ? 1 : 0)`
- **ctor** `writeByte(this.modelTextures ? 1 : 0)`
- **ctor** `writeByte(this.mapGeometry ? 1 : 0)`
- **ctor** `writeByte(this.itemIcons ? 1 : 0)`

