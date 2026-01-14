# protocol/packets/asseteditor/AssetEditorUpdateJsonAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorUpdateJsonAsset.java`

## Types

### class `AssetEditorUpdateJsonAsset`

```java
public class AssetEditorUpdateJsonAsset implements Packet /* */
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int assetIndex`  
  _public_
- `String assetType`  
  _public_
- `int assetTypeLen`
- `int assetTypeLen`
- `int assetTypeOffset`
- `int assetTypeOffsetSlot`
- `JsonUpdateCommand[] commands`  
  _public_
- `int commandsCount`
- `< commandsCount`
- `int commandsCount`
- `< commandsCount`
- `int commandsOffset`
- `int commandsOffsetSlot`
- `int commandsSize`
- `AssetEditorUpdateJsonAsset copy`
- `return copy`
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
- `AssetEditorUpdateJsonAsset obj`
- `return obj`
- `AssetEditorUpdateJsonAsset other`
- `int PACKET_ID`  
  _final_
- `AssetPath path`  
  _public_
- `int pathOffset`
- `int pathOffsetSlot`
- `ValidationResult pathResult`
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
- `int token`  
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
- `int varPos2`

#### Methods / Constructors

- **ctor** `arrayTooLong("Commands", commandsCount, 4096000)`
- **ctor** `arrayTooLong("Commands", this.commands.length, 4096000)`
- **method** `public AssetEditorUpdateJsonAsset(int token, @Nullable String assetType, @Nullable AssetPath path, int assetIndex, @Nullable JsonUpdateCommand[] commands)`
- **method** `public AssetEditorUpdateJsonAsset(@Nonnull AssetEditorUpdateJsonAsset other)`
- **method** `new AssetEditorUpdateJsonAsset()`
- **method** `new AssetEditorUpdateJsonAsset()`
- **method** `public AssetEditorUpdateJsonAsset()`
- **method** `AssetEditorUpdateJsonAsset clone()`  
  _public_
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
- **method** `AssetEditorUpdateJsonAsset deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos1)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 21 bytes")`
- **ctor** `error("Invalid offset for AssetType")`
- **ctor** `error("Offset out of bounds for AssetType")`
- **ctor** `error("Invalid string length for AssetType")`
- **ctor** `error("AssetType exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading AssetType")`
- **ctor** `error("Invalid offset for Path")`
- **ctor** `error("Offset out of bounds for Path")`
- **ctor** `error("Invalid offset for Commands")`
- **ctor** `error("Offset out of bounds for Commands")`
- **ctor** `error("Invalid array count for Commands")`
- **ctor** `error("Commands exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < commandsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < commandsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.token)`
- **ctor** `hashCode(this.assetType)`
- **ctor** `hashCode(this.path)`
- **ctor** `hashCode(this.assetIndex)`
- **ctor** `if(this.assetType != null)`
- **ctor** `if(this.path != null)`
- **ctor** `if(this.commands != null)`
- **ctor** `if(this.commands != null)`
- **ctor** `if(assetTypeOffset < 0)`
- **ctor** `if(assetTypeLen < 0)`
- **ctor** `if(assetTypeLen > 4096000)`
- **ctor** `if(pathOffset < 0)`
- **ctor** `if(commandsOffset < 0)`
- **ctor** `if(commandsCount < 0)`
- **ctor** `if(commandsCount > 4096000)`
- **ctor** `if(obj instanceof AssetEditorUpdateJsonAsset)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, pos2)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("AssetType", assetTypeLen)`
- **ctor** `negativeLength("Commands", commandsCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(assetTypeOffsetSlot, -1)`
- **ctor** `setIntLE(pathOffsetSlot, -1)`
- **ctor** `setIntLE(commandsOffsetSlot, -1)`
- **ctor** `stringSize(this.assetType)`
- **ctor** `stringTooLong("AssetType", assetTypeLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.commands.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.token)`
- **ctor** `writeIntLE(this.assetIndex)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.assetType, 4096000)`

