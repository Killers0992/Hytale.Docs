# protocol/packets/asseteditor/AssetEditorAssetListUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorAssetListUpdate.java`

## Types

### class `AssetEditorAssetListUpdate`

```java
public class AssetEditorAssetListUpdate implements Packet /* */
```

#### Fields

- `AssetEditorFileEntry[] additions`  
  _public_
- `int additionsCount`
- `< additionsCount`
- `int additionsCount`
- `< additionsCount`
- `int additionsOffset`
- `int additionsOffsetSlot`
- `int additionsSize`
- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `AssetEditorAssetListUpdate copy`
- `return copy`
- `AssetEditorFileEntry[] deletions`  
  _public_
- `int deletionsCount`
- `< deletionsCount`
- `int deletionsCount`
- `< deletionsCount`
- `int deletionsOffset`
- `int deletionsOffsetSlot`
- `int deletionsSize`
- `int elemPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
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
- `AssetEditorAssetListUpdate obj`
- `return obj`
- `AssetEditorAssetListUpdate other`
- `String pack`  
  _public_
- `int PACKET_ID`  
  _final_
- `int packLen`
- `int packLen`
- `int packOffset`
- `int packOffsetSlot`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `ValidationResult structResult`
- `ValidationResult structResult`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`

#### Methods / Constructors

- **ctor** `arrayTooLong("Additions", additionsCount, 4096000)`
- **ctor** `arrayTooLong("Deletions", deletionsCount, 4096000)`
- **ctor** `arrayTooLong("Additions", this.additions.length, 4096000)`
- **ctor** `arrayTooLong("Deletions", this.deletions.length, 4096000)`
- **method** `public AssetEditorAssetListUpdate(@Nullable String pack, @Nullable AssetEditorFileEntry[] additions, @Nullable AssetEditorFileEntry[] deletions)`
- **method** `public AssetEditorAssetListUpdate()`
- **method** `public AssetEditorAssetListUpdate(@Nonnull AssetEditorAssetListUpdate other)`
- **method** `new AssetEditorAssetListUpdate()`
- **method** `new AssetEditorAssetListUpdate()`
- **method** `AssetEditorAssetListUpdate clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `AssetEditorAssetListUpdate deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for Pack")`
- **ctor** `error("Offset out of bounds for Pack")`
- **ctor** `error("Invalid string length for Pack")`
- **ctor** `error("Pack exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Pack")`
- **ctor** `error("Invalid offset for Additions")`
- **ctor** `error("Offset out of bounds for Additions")`
- **ctor** `error("Invalid array count for Additions")`
- **ctor** `error("Additions exceeds max length 4096000")`
- **ctor** `error("Invalid offset for Deletions")`
- **ctor** `error("Offset out of bounds for Deletions")`
- **ctor** `error("Invalid array count for Deletions")`
- **ctor** `error("Deletions exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < additionsCount; i++)`
- **ctor** `for(int i = 0; i < deletionsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < additionsCount; i++)`
- **ctor** `for(int i = 0; i < deletionsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.pack)`
- **ctor** `if(this.pack != null)`
- **ctor** `if(this.additions != null)`
- **ctor** `if(this.deletions != null)`
- **ctor** `if(this.additions != null)`
- **ctor** `if(this.deletions != null)`
- **ctor** `if(packOffset < 0)`
- **ctor** `if(packLen < 0)`
- **ctor** `if(packLen > 4096000)`
- **ctor** `if(additionsOffset < 0)`
- **ctor** `if(additionsCount < 0)`
- **ctor** `if(additionsCount > 4096000)`
- **ctor** `if(deletionsOffset < 0)`
- **ctor** `if(deletionsCount < 0)`
- **ctor** `if(deletionsCount > 4096000)`
- **ctor** `if(obj instanceof AssetEditorAssetListUpdate)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buf, pos2)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Pack", packLen)`
- **ctor** `negativeLength("Additions", additionsCount)`
- **ctor** `negativeLength("Deletions", deletionsCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(packOffsetSlot, -1)`
- **ctor** `setIntLE(additionsOffsetSlot, -1)`
- **ctor** `setIntLE(deletionsOffsetSlot, -1)`
- **ctor** `stringSize(this.pack)`
- **ctor** `stringTooLong("Pack", packLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.additions.length)`
- **ctor** `write(buf, this.deletions.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.pack, 4096000)`

