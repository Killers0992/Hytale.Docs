# protocol/packets/asseteditor/AssetEditorAssetUpdated.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorAssetUpdated.java`

## Types

### class `AssetEditorAssetUpdated`

```java
public class AssetEditorAssetUpdated implements Packet /* */
```

#### Fields

- `int arrLen`
- `AssetEditorAssetUpdated copy`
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
- `AssetEditorAssetUpdated obj`
- `return obj`
- `AssetEditorAssetUpdated other`
- `int PACKET_ID`  
  _final_
- `AssetPath path`  
  _public_
- `int pathOffset`
- `int pathOffsetSlot`
- `ValidationResult pathResult`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `int startPos`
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

- **ctor** `arrayTooLong("Data", dataCount, 4096000)`
- **ctor** `arrayTooLong("Data", this.data.length, 4096000)`
- **method** `public AssetEditorAssetUpdated()`
- **method** `public AssetEditorAssetUpdated(@Nullable AssetPath path, @Nullable byte[] data)`
- **method** `public AssetEditorAssetUpdated(@Nonnull AssetEditorAssetUpdated other)`
- **method** `new AssetEditorAssetUpdated()`
- **method** `new AssetEditorAssetUpdated()`
- **method** `AssetEditorAssetUpdated clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `AssetEditorAssetUpdated deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for Path")`
- **ctor** `error("Offset out of bounds for Path")`
- **ctor** `error("Invalid offset for Data")`
- **ctor** `error("Offset out of bounds for Data")`
- **ctor** `error("Invalid array count for Data")`
- **ctor** `error("Data exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Data")`
- **ctor** `for(int i = 0; i < dataCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(varPos1 + varIntLen + i * 1)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.path)`
- **ctor** `hashCode(this.data)`
- **ctor** `if(this.path != null)`
- **ctor** `if(this.data != null)`
- **ctor** `if(pathOffset < 0)`
- **ctor** `if(dataOffset < 0)`
- **ctor** `if(dataCount < 0)`
- **ctor** `if(dataCount > 4096000)`
- **ctor** `if(obj instanceof AssetEditorAssetUpdated)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Data", dataCount)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(pathOffsetSlot, -1)`
- **ctor** `setIntLE(dataOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.data.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

