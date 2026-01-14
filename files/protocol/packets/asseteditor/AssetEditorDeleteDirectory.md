# protocol/packets/asseteditor/AssetEditorDeleteDirectory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorDeleteDirectory.java`

## Types

### class `AssetEditorDeleteDirectory`

```java
public class AssetEditorDeleteDirectory implements Packet /* */
```

#### Fields

- `AssetEditorDeleteDirectory copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `AssetEditorDeleteDirectory obj`
- `return obj`
- `AssetEditorDeleteDirectory other`
- `int PACKET_ID`  
  _final_
- `AssetPath path`  
  _public_
- `ValidationResult pathResult`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int token`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorDeleteDirectory()`
- **method** `public AssetEditorDeleteDirectory(int token, @Nullable AssetPath path)`
- **method** `public AssetEditorDeleteDirectory(@Nonnull AssetEditorDeleteDirectory other)`
- **method** `new AssetEditorDeleteDirectory()`
- **method** `new AssetEditorDeleteDirectory()`
- **method** `AssetEditorDeleteDirectory clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `AssetEditorDeleteDirectory deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof AssetEditorDeleteDirectory)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.token)`

