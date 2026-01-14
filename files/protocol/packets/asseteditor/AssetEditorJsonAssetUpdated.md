# protocol/packets/asseteditor/AssetEditorJsonAssetUpdated.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorJsonAssetUpdated.java`

## Types

### class `AssetEditorJsonAssetUpdated`

```java
public class AssetEditorJsonAssetUpdated implements Packet /* */
```

#### Fields

- `int arrLen`
- `< arrLen`
- `JsonUpdateCommand[] commands`  
  _public_
- `int commandsCount`
- `< commandsCount`
- `int commandsCount`
- `< commandsCount`
- `int commandsOffset`
- `int commandsOffsetSlot`
- `int commandsSize`
- `AssetEditorJsonAssetUpdated copy`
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
- `AssetEditorJsonAssetUpdated obj`
- `return obj`
- `AssetEditorJsonAssetUpdated other`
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
- `ValidationResult structResult`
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

- **ctor** `arrayTooLong("Commands", commandsCount, 4096000)`
- **ctor** `arrayTooLong("Commands", this.commands.length, 4096000)`
- **method** `public AssetEditorJsonAssetUpdated()`
- **method** `public AssetEditorJsonAssetUpdated(@Nullable AssetPath path, @Nullable JsonUpdateCommand[] commands)`
- **method** `public AssetEditorJsonAssetUpdated(@Nonnull AssetEditorJsonAssetUpdated other)`
- **method** `new AssetEditorJsonAssetUpdated()`
- **method** `new AssetEditorJsonAssetUpdated()`
- **method** `AssetEditorJsonAssetUpdated clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `AssetEditorJsonAssetUpdated deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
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
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.path)`
- **ctor** `if(this.path != null)`
- **ctor** `if(this.commands != null)`
- **ctor** `if(this.commands != null)`
- **ctor** `if(pathOffset < 0)`
- **ctor** `if(commandsOffset < 0)`
- **ctor** `if(commandsCount < 0)`
- **ctor** `if(commandsCount > 4096000)`
- **ctor** `if(obj instanceof AssetEditorJsonAssetUpdated)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Commands", commandsCount)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(pathOffsetSlot, -1)`
- **ctor** `setIntLE(commandsOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.commands.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

