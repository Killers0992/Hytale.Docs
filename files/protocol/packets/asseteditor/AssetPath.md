# protocol/packets/asseteditor/AssetPath.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetPath.java`

## Types

### class `AssetPath`

```java
public class AssetPath
```

#### Fields

- `AssetPath copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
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
- `AssetPath obj`
- `return obj`
- `AssetPath other`
- `String pack`  
  _public_
- `int packLen`
- `int packLen`
- `int packOffset`
- `int packOffsetSlot`
- `String path`  
  _public_
- `int pathLen`
- `int pathLen`
- `int pathOffset`
- `int pathOffsetSlot`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int size`
- `return size`
- `int sl`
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

- **method** `public AssetPath()`
- **method** `public AssetPath(@Nullable String pack, @Nullable String path)`
- **method** `public AssetPath(@Nonnull AssetPath other)`
- **method** `new AssetPath()`
- **method** `new AssetPath()`
- **method** `AssetPath clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetPath deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for Pack")`
- **ctor** `error("Offset out of bounds for Pack")`
- **ctor** `error("Invalid string length for Pack")`
- **ctor** `error("Pack exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Pack")`
- **ctor** `error("Invalid offset for Path")`
- **ctor** `error("Offset out of bounds for Path")`
- **ctor** `error("Invalid string length for Path")`
- **ctor** `error("Path exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Path")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `hash(new Object[] { this.pack, this.path })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.pack != null)`
- **ctor** `if(this.path != null)`
- **ctor** `if(packOffset < 0)`
- **ctor** `if(packLen < 0)`
- **ctor** `if(packLen > 4096000)`
- **ctor** `if(pathOffset < 0)`
- **ctor** `if(pathLen < 0)`
- **ctor** `if(pathLen > 4096000)`
- **ctor** `if(obj instanceof AssetPath)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Pack", packLen)`
- **ctor** `negativeLength("Path", pathLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(packOffsetSlot, -1)`
- **ctor** `setIntLE(pathOffsetSlot, -1)`
- **ctor** `stringSize(this.pack)`
- **ctor** `stringSize(this.path)`
- **ctor** `stringTooLong("Pack", packLen, 4096000)`
- **ctor** `stringTooLong("Path", pathLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.pack, 4096000)`
- **ctor** `writeVarString(buf, this.path, 4096000)`

