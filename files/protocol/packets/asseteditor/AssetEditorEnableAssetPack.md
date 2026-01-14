# protocol/packets/asseteditor/AssetEditorEnableAssetPack.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorEnableAssetPack.java`

## Types

### class `AssetEditorEnableAssetPack`

```java
public class AssetEditorEnableAssetPack implements Packet
```

#### Fields

- `AssetEditorEnableAssetPack copy`
- `return copy`
- `boolean enabled`  
  _public_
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
- `AssetEditorEnableAssetPack obj`
- `return obj`
- `AssetEditorEnableAssetPack other`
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

- **method** `public AssetEditorEnableAssetPack()`
- **method** `public AssetEditorEnableAssetPack(@Nullable String id, boolean enabled)`
- **method** `public AssetEditorEnableAssetPack(@Nonnull AssetEditorEnableAssetPack other)`
- **method** `new AssetEditorEnableAssetPack()`
- **method** `new AssetEditorEnableAssetPack()`
- **method** `AssetEditorEnableAssetPack clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorEnableAssetPack deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(obj instanceof AssetEditorEnableAssetPack)`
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
- **ctor** `writeByte(this.enabled ? 1 : 0)`
- **ctor** `writeVarString(buf, this.id, 4096000)`

