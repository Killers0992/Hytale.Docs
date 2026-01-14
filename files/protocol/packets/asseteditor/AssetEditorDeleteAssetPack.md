# protocol/packets/asseteditor/AssetEditorDeleteAssetPack.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorDeleteAssetPack.java`

## Types

### class `AssetEditorDeleteAssetPack`

```java
public class AssetEditorDeleteAssetPack implements Packet
```

#### Fields

- `AssetEditorDeleteAssetPack copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idVarLen`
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
- `AssetEditorDeleteAssetPack obj`
- `return obj`
- `AssetEditorDeleteAssetPack other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorDeleteAssetPack()`
- **method** `public AssetEditorDeleteAssetPack(@Nullable String id)`
- **method** `public AssetEditorDeleteAssetPack(@Nonnull AssetEditorDeleteAssetPack other)`
- **method** `new AssetEditorDeleteAssetPack()`
- **method** `new AssetEditorDeleteAssetPack()`
- **method** `AssetEditorDeleteAssetPack clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorDeleteAssetPack deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.id, other.id)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.id })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(obj instanceof AssetEditorDeleteAssetPack)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, this.id, 4096000)`

