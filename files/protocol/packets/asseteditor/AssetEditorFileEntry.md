# protocol/packets/asseteditor/AssetEditorFileEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorFileEntry.java`

## Types

### class `AssetEditorFileEntry`

```java
public class AssetEditorFileEntry
```

#### Fields

- `AssetEditorFileEntry copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean isDirectory`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `AssetEditorFileEntry obj`
- `return obj`
- `AssetEditorFileEntry other`
- `String path`  
  _public_
- `int pathLen`
- `int pathLen`
- `int pathVarLen`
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

- **method** `public AssetEditorFileEntry()`
- **method** `public AssetEditorFileEntry(@Nullable String path, boolean isDirectory)`
- **method** `public AssetEditorFileEntry(@Nonnull AssetEditorFileEntry other)`
- **method** `new AssetEditorFileEntry()`
- **method** `new AssetEditorFileEntry()`
- **method** `AssetEditorFileEntry clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetEditorFileEntry deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid string length for Path")`
- **ctor** `error("Path exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Path")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(pathLen < 0)`
- **ctor** `if(pathLen > 4096000)`
- **ctor** `if(obj instanceof AssetEditorFileEntry)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Path", pathLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.path)`
- **ctor** `stringTooLong("Path", pathLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.isDirectory ? 1 : 0)`
- **ctor** `writeVarString(buf, this.path, 4096000)`

