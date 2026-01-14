# protocol/packets/asseteditor/AssetInfo.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetInfo.java`

## Types

### class `AssetInfo`

```java
public class AssetInfo
```

#### Fields

- `AssetInfo copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean isDeleted`  
  _public_
- `boolean isNew`  
  _public_
- `long lastModificationDate`  
  _public_
- `String lastModificationUsername`  
  _public_
- `int lastModificationUsernameLen`
- `int lastModificationUsernameLen`
- `int lastModificationUsernameOffset`
- `int lastModificationUsernameOffsetSlot`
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
- `AssetInfo obj`
- `return obj`
- `AssetPath oldPath`  
  _public_
- `int oldPathOffset`
- `int oldPathOffsetSlot`
- `ValidationResult oldPathResult`
- `AssetInfo other`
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
- `int varPos2`

#### Methods / Constructors

- **method** `public AssetInfo()`
- **method** `public AssetInfo(@Nullable AssetPath path, @Nullable AssetPath oldPath, boolean isDeleted, boolean isNew, long lastModificationDate, @Nullable String lastModificationUsername)`
- **method** `public AssetInfo(@Nonnull AssetInfo other)`
- **method** `new AssetInfo()`
- **method** `new AssetInfo()`
- **method** `AssetInfo clone()`  
  _public_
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
- **method** `AssetInfo deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 23 bytes")`
- **ctor** `error("Invalid offset for Path")`
- **ctor** `error("Offset out of bounds for Path")`
- **ctor** `error("Invalid offset for OldPath")`
- **ctor** `error("Offset out of bounds for OldPath")`
- **ctor** `error("Invalid offset for LastModificationUsername")`
- **ctor** `error("Offset out of bounds for LastModificationUsername")`
- **ctor** `error("Invalid string length for LastModificationUsername")`
- **ctor** `error("LastModificationUsername exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading LastModificationUsername")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getLongLE(offset + 3)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.path != null)`
- **ctor** `if(this.oldPath != null)`
- **ctor** `if(this.lastModificationUsername != null)`
- **ctor** `if(pathOffset < 0)`
- **ctor** `if(oldPathOffset < 0)`
- **ctor** `if(lastModificationUsernameOffset < 0)`
- **ctor** `if(lastModificationUsernameLen < 0)`
- **ctor** `if(lastModificationUsernameLen > 4096000)`
- **ctor** `if(obj instanceof AssetInfo)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("LastModificationUsername", lastModificationUsernameLen)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(pathOffsetSlot, -1)`
- **ctor** `setIntLE(oldPathOffsetSlot, -1)`
- **ctor** `setIntLE(lastModificationUsernameOffsetSlot, -1)`
- **ctor** `stringSize(this.lastModificationUsername)`
- **ctor** `stringTooLong("LastModificationUsername", lastModificationUsernameLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.isDeleted ? 1 : 0)`
- **ctor** `writeByte(this.isNew ? 1 : 0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeLongLE(this.lastModificationDate)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.lastModificationUsername, 4096000)`

