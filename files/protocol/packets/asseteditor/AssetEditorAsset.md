# protocol/packets/asseteditor/AssetEditorAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetEditorAsset.java`

## Types

### class `AssetEditorAsset`

```java
public class AssetEditorAsset
```

#### Fields

- `AssetEditorAsset copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String hash`  
  _public_
- `int hashLen`
- `int hashLen`
- `int hashOffset`
- `int hashOffsetSlot`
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
- `AssetEditorAsset obj`
- `return obj`
- `AssetEditorAsset other`
- `AssetPath path`  
  _public_
- `int pathOffset`
- `int pathOffsetSlot`
- `ValidationResult pathResult`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `public AssetEditorAsset()`
- **method** `public AssetEditorAsset(@Nullable String hash, @Nullable AssetPath path)`
- **method** `public AssetEditorAsset(@Nonnull AssetEditorAsset other)`
- **method** `new AssetEditorAsset()`
- **method** `new AssetEditorAsset()`
- **method** `AssetEditorAsset clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `AssetEditorAsset deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for Hash")`
- **ctor** `error("Offset out of bounds for Hash")`
- **ctor** `error("Invalid string length for Hash")`
- **ctor** `error("Hash exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Hash")`
- **ctor** `error("Invalid offset for Path")`
- **ctor** `error("Offset out of bounds for Path")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `hash(new Object[] { this.hash, this.path })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.hash != null)`
- **ctor** `if(this.path != null)`
- **ctor** `if(hashOffset < 0)`
- **ctor** `if(hashLen < 0)`
- **ctor** `if(hashLen > 4096000)`
- **ctor** `if(pathOffset < 0)`
- **ctor** `if(obj instanceof AssetEditorAsset)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Hash", hashLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(hashOffsetSlot, -1)`
- **ctor** `setIntLE(pathOffsetSlot, -1)`
- **ctor** `stringSize(this.hash)`
- **ctor** `stringTooLong("Hash", hashLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.hash, 4096000)`

