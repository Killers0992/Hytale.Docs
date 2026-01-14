# protocol/packets/asseteditor/AssetEditorCreateAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorCreateAsset.java`

## Types

### class `AssetEditorCreateAsset`

```java
public class AssetEditorCreateAsset implements Packet /* */
```

#### Fields

- `int arrLen`
- `String buttonId`  
  _public_
- `int buttonIdLen`
- `int buttonIdLen`
- `int buttonIdOffset`
- `int buttonIdOffsetSlot`
- `AssetEditorCreateAsset copy`
- `return copy`
- `byte[] data`  
  _public_
- `int dataCount`
- `< dataCount`
- `int dataCount`
- `int dataOffset`
- `int dataOffsetSlot`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `AssetEditorCreateAsset obj`
- `return obj`
- `AssetEditorCreateAsset other`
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
- `AssetEditorRebuildCaches rebuildCaches`  
  _public_
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int startPos`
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

- **ctor** `arrayTooLong("Data", dataCount, 4096000)`
- **ctor** `arrayTooLong("Data", this.data.length, 4096000)`
- **method** `public AssetEditorCreateAsset(int token, @Nullable AssetPath path, @Nullable byte[] data, @Nullable AssetEditorRebuildCaches rebuildCaches, @Nullable String buttonId)`
- **method** `public AssetEditorCreateAsset()`
- **method** `public AssetEditorCreateAsset(@Nonnull AssetEditorCreateAsset other)`
- **method** `new AssetEditorCreateAsset()`
- **method** `new AssetEditorCreateAsset()`
- **method** `AssetEditorCreateAsset clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `AssetEditorCreateAsset deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **ctor** `deserialize(buf, varPos0)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 22 bytes")`
- **ctor** `error("Invalid offset for Path")`
- **ctor** `error("Offset out of bounds for Path")`
- **ctor** `error("Invalid offset for Data")`
- **ctor** `error("Offset out of bounds for Data")`
- **ctor** `error("Invalid array count for Data")`
- **ctor** `error("Data exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Data")`
- **ctor** `error("Invalid offset for ButtonId")`
- **ctor** `error("Offset out of bounds for ButtonId")`
- **ctor** `error("Invalid string length for ButtonId")`
- **ctor** `error("ButtonId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ButtonId")`
- **ctor** `for(int i = 0; i < dataCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(varPos1 + varIntLen + i * 1)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.token)`
- **ctor** `hashCode(this.path)`
- **ctor** `hashCode(this.data)`
- **ctor** `hashCode(this.rebuildCaches)`
- **ctor** `hashCode(this.buttonId)`
- **ctor** `if(this.rebuildCaches != null)`
- **ctor** `if(this.path != null)`
- **ctor** `if(this.data != null)`
- **ctor** `if(this.buttonId != null)`
- **ctor** `if(pathOffset < 0)`
- **ctor** `if(dataOffset < 0)`
- **ctor** `if(dataCount < 0)`
- **ctor** `if(dataCount > 4096000)`
- **ctor** `if(buttonIdOffset < 0)`
- **ctor** `if(buttonIdLen < 0)`
- **ctor** `if(buttonIdLen > 4096000)`
- **ctor** `if(obj instanceof AssetEditorCreateAsset)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Data", dataCount)`
- **ctor** `negativeLength("ButtonId", buttonIdLen)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(pathOffsetSlot, -1)`
- **ctor** `setIntLE(dataOffsetSlot, -1)`
- **ctor** `setIntLE(buttonIdOffsetSlot, -1)`
- **ctor** `stringSize(this.buttonId)`
- **ctor** `stringTooLong("ButtonId", buttonIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.data.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`
- **ctor** `writeIntLE(this.token)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.buttonId, 4096000)`
- **ctor** `writeZero(5)`

