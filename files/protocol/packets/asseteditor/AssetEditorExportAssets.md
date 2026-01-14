# protocol/packets/asseteditor/AssetEditorExportAssets.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorExportAssets.java`

## Types

### class `AssetEditorExportAssets`

```java
public class AssetEditorExportAssets implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `AssetEditorExportAssets copy`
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
- `AssetEditorExportAssets obj`
- `return obj`
- `AssetEditorExportAssets other`
- `int PACKET_ID`  
  _final_
- `AssetPath[] paths`  
  _public_
- `int pathsCount`
- `< pathsCount`
- `int pathsCount`
- `< pathsCount`
- `int pathsSize`
- `int pathsVarLen`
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

- **ctor** `arrayTooLong("Paths", pathsCount, 4096000)`
- **ctor** `arrayTooLong("Paths", this.paths.length, 4096000)`
- **method** `public AssetEditorExportAssets()`
- **method** `public AssetEditorExportAssets(@Nullable AssetPath[] paths)`
- **method** `public AssetEditorExportAssets(@Nonnull AssetEditorExportAssets other)`
- **method** `new AssetEditorExportAssets()`
- **method** `new AssetEditorExportAssets()`
- **method** `AssetEditorExportAssets clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `AssetEditorExportAssets deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for Paths")`
- **ctor** `error("Paths exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < pathsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < pathsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.paths != null)`
- **ctor** `if(this.paths != null)`
- **ctor** `if(pathsCount < 0)`
- **ctor** `if(pathsCount > 4096000)`
- **ctor** `if(obj instanceof AssetEditorExportAssets)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Paths", pathsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(pathsCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.paths.length)`
- **ctor** `writeByte(nullBits)`

