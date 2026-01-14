# protocol/packets/asseteditor/AssetEditorAssetListSetup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorAssetListSetup.java`

## Types

### class `AssetEditorAssetListSetup`

```java
public class AssetEditorAssetListSetup implements Packet /* */
```

#### Fields

- `int arrLen`
- `< arrLen`
- `boolean canBeDeleted`  
  _public_
- `AssetEditorAssetListSetup copy`
- `return copy`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `boolean isReadOnly`  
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
- `AssetEditorAssetListSetup obj`
- `return obj`
- `AssetEditorAssetListSetup other`
- `String pack`  
  _public_
- `int PACKET_ID`  
  _final_
- `int packLen`
- `int packLen`
- `int packOffset`
- `int packOffsetSlot`
- `AssetEditorFileEntry[] paths`  
  _public_
- `int pathsCount`
- `< pathsCount`
- `int pathsCount`
- `< pathsCount`
- `int pathsOffset`
- `int pathsOffsetSlot`
- `int pathsSize`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `ValidationResult structResult`
- `AssetEditorFileTree tree`  
  _public_
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("Paths", pathsCount, 4096000)`
- **ctor** `arrayTooLong("Paths", this.paths.length, 4096000)`
- **method** `public AssetEditorAssetListSetup(@Nullable String pack, boolean isReadOnly, boolean canBeDeleted, @Nonnull AssetEditorFileTree tree, @Nullable AssetEditorFileEntry[] paths)`
- **method** `public AssetEditorAssetListSetup(@Nonnull AssetEditorAssetListSetup other)`
- **method** `new AssetEditorAssetListSetup()`
- **method** `new AssetEditorAssetListSetup()`
- **method** `public AssetEditorAssetListSetup()`
- **method** `AssetEditorAssetListSetup clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `AssetEditorAssetListSetup deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 12 bytes")`
- **ctor** `error("Invalid offset for Pack")`
- **ctor** `error("Offset out of bounds for Pack")`
- **ctor** `error("Invalid string length for Pack")`
- **ctor** `error("Pack exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Pack")`
- **ctor** `error("Invalid offset for Paths")`
- **ctor** `error("Offset out of bounds for Paths")`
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
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.pack)`
- **ctor** `hashCode(this.isReadOnly)`
- **ctor** `hashCode(this.canBeDeleted)`
- **ctor** `hashCode(this.tree)`
- **ctor** `if(this.pack != null)`
- **ctor** `if(this.paths != null)`
- **ctor** `if(this.paths != null)`
- **ctor** `if(packOffset < 0)`
- **ctor** `if(packLen < 0)`
- **ctor** `if(packLen > 4096000)`
- **ctor** `if(pathsOffset < 0)`
- **ctor** `if(pathsCount < 0)`
- **ctor** `if(pathsCount > 4096000)`
- **ctor** `if(obj instanceof AssetEditorAssetListSetup)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Pack", packLen)`
- **ctor** `negativeLength("Paths", pathsCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(packOffsetSlot, -1)`
- **ctor** `setIntLE(pathsOffsetSlot, -1)`
- **ctor** `stringSize(this.pack)`
- **ctor** `stringTooLong("Pack", packLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.paths.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.isReadOnly ? 1 : 0)`
- **ctor** `writeByte(this.canBeDeleted ? 1 : 0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.pack, 4096000)`

