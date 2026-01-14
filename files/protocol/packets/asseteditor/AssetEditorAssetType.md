# protocol/packets/asseteditor/AssetEditorAssetType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorAssetType.java`

## Types

### class `AssetEditorAssetType`

```java
public class AssetEditorAssetType
```

#### Fields

- `AssetEditorAssetType copy`
- `return copy`
- `AssetEditorEditorType editorType`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `String fileExtension`  
  _public_
- `int fileExtensionLen`
- `int fileExtensionLen`
- `int fileExtensionOffset`
- `int fileExtensionOffsetSlot`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String icon`  
  _public_
- `int iconLen`
- `int iconLen`
- `int iconOffset`
- `int iconOffsetSlot`
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `boolean isColoredIcon`  
  _public_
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
- `AssetEditorAssetType obj`
- `return obj`
- `AssetEditorAssetType other`
- `String path`  
  _public_
- `int pathLen`
- `int pathLen`
- `int pathOffset`
- `int pathOffsetSlot`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`

#### Methods / Constructors

- **method** `public AssetEditorAssetType(@Nullable String id, @Nullable String icon, boolean isColoredIcon, @Nullable String path, @Nullable String fileExtension, @Nonnull AssetEditorEditorType editorType)`
- **method** `public AssetEditorAssetType(@Nonnull AssetEditorAssetType other)`
- **method** `new AssetEditorAssetType()`
- **method** `new AssetEditorAssetType()`
- **method** `public AssetEditorAssetType()`
- **method** `AssetEditorAssetType clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorAssetType deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 19 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Icon")`
- **ctor** `error("Offset out of bounds for Icon")`
- **ctor** `error("Invalid string length for Icon")`
- **ctor** `error("Icon exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Icon")`
- **ctor** `error("Invalid offset for Path")`
- **ctor** `error("Offset out of bounds for Path")`
- **ctor** `error("Invalid string length for Path")`
- **ctor** `error("Path exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Path")`
- **ctor** `error("Invalid offset for FileExtension")`
- **ctor** `error("Offset out of bounds for FileExtension")`
- **ctor** `error("Invalid string length for FileExtension")`
- **ctor** `error("FileExtension exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading FileExtension")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 3)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 3)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 3)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.id != null)`
- **ctor** `if(this.icon != null)`
- **ctor** `if(this.path != null)`
- **ctor** `if(this.fileExtension != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(iconOffset < 0)`
- **ctor** `if(iconLen < 0)`
- **ctor** `if(iconLen > 4096000)`
- **ctor** `if(pathOffset < 0)`
- **ctor** `if(pathLen < 0)`
- **ctor** `if(pathLen > 4096000)`
- **ctor** `if(fileExtensionOffset < 0)`
- **ctor** `if(fileExtensionLen < 0)`
- **ctor** `if(fileExtensionLen > 4096000)`
- **ctor** `if(obj instanceof AssetEditorAssetType)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Icon", iconLen)`
- **ctor** `negativeLength("Path", pathLen)`
- **ctor** `negativeLength("FileExtension", fileExtensionLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos3, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(iconOffsetSlot, -1)`
- **ctor** `setIntLE(pathOffsetSlot, -1)`
- **ctor** `setIntLE(fileExtensionOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringSize(this.icon)`
- **ctor** `stringSize(this.path)`
- **ctor** `stringSize(this.fileExtension)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **ctor** `stringTooLong("Icon", iconLen, 4096000)`
- **ctor** `stringTooLong("Path", pathLen, 4096000)`
- **ctor** `stringTooLong("FileExtension", fileExtensionLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.isColoredIcon ? 1 : 0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeVarString(buf, this.icon, 4096000)`
- **ctor** `writeVarString(buf, this.path, 4096000)`
- **ctor** `writeVarString(buf, this.fileExtension, 4096000)`

