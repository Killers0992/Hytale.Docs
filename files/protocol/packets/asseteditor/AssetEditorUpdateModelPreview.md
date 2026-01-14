# protocol/packets/asseteditor/AssetEditorUpdateModelPreview.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorUpdateModelPreview.java`

## Types

### class `AssetEditorUpdateModelPreview`

```java
public class AssetEditorUpdateModelPreview implements Packet /* */
```

#### Fields

- `AssetPath assetPath`  
  _public_
- `int assetPathOffset`
- `int assetPathOffsetSlot`
- `ValidationResult assetPathResult`
- `BlockType block`  
  _public_
- `int blockOffset`
- `int blockOffsetSlot`
- `ValidationResult blockResult`
- `AssetEditorPreviewCameraSettings camera`  
  _public_
- `AssetEditorUpdateModelPreview copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `Model model`  
  _public_
- `int modelOffset`
- `int modelOffsetSlot`
- `ValidationResult modelResult`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `AssetEditorUpdateModelPreview obj`
- `return obj`
- `AssetEditorUpdateModelPreview other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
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
- `int varPos2`

#### Methods / Constructors

- **method** `public AssetEditorUpdateModelPreview()`
- **method** `public AssetEditorUpdateModelPreview(@Nullable AssetPath assetPath, @Nullable Model model, @Nullable BlockType block, @Nullable AssetEditorPreviewCameraSettings camera)`
- **method** `public AssetEditorUpdateModelPreview(@Nonnull AssetEditorUpdateModelPreview other)`
- **method** `new AssetEditorUpdateModelPreview()`
- **method** `new AssetEditorUpdateModelPreview()`
- **method** `AssetEditorUpdateModelPreview clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `AssetEditorUpdateModelPreview deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **ctor** `deserialize(buf, varPos2)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 42 bytes")`
- **ctor** `error("Invalid offset for AssetPath")`
- **ctor** `error("Offset out of bounds for AssetPath")`
- **ctor** `error("Invalid offset for Model")`
- **ctor** `error("Offset out of bounds for Model")`
- **ctor** `error("Invalid offset for Block")`
- **ctor** `error("Offset out of bounds for Block")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 30)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `getIntLE(offset + 30)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `getIntLE(offset + 30)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `hash(new Object[] { this.assetPath, this.model, this.block, this.camera })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.camera != null)`
- **ctor** `if(this.assetPath != null)`
- **ctor** `if(this.model != null)`
- **ctor** `if(this.block != null)`
- **ctor** `if(assetPathOffset < 0)`
- **ctor** `if(modelOffset < 0)`
- **ctor** `if(blockOffset < 0)`
- **ctor** `if(obj instanceof AssetEditorUpdateModelPreview)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(assetPathOffsetSlot, -1)`
- **ctor** `setIntLE(modelOffsetSlot, -1)`
- **ctor** `setIntLE(blockOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeZero(29)`

