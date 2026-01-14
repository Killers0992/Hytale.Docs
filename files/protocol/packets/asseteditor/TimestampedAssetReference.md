# protocol/packets/asseteditor/TimestampedAssetReference.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/TimestampedAssetReference.java`

## Types

### class `TimestampedAssetReference`

```java
public class TimestampedAssetReference
```

#### Fields

- `TimestampedAssetReference copy`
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
- `TimestampedAssetReference obj`
- `return obj`
- `TimestampedAssetReference other`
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
- `String timestamp`  
  _public_
- `int timestampLen`
- `int timestampLen`
- `int timestampOffset`
- `int timestampOffsetSlot`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `TimestampedAssetReference clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `TimestampedAssetReference deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for Path")`
- **ctor** `error("Offset out of bounds for Path")`
- **ctor** `error("Invalid offset for Timestamp")`
- **ctor** `error("Offset out of bounds for Timestamp")`
- **ctor** `error("Invalid string length for Timestamp")`
- **ctor** `error("Timestamp exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Timestamp")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `hash(new Object[] { this.path, this.timestamp })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.path != null)`
- **ctor** `if(this.timestamp != null)`
- **ctor** `if(pathOffset < 0)`
- **ctor** `if(timestampOffset < 0)`
- **ctor** `if(timestampLen < 0)`
- **ctor** `if(timestampLen > 4096000)`
- **ctor** `if(obj instanceof TimestampedAssetReference)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Timestamp", timestampLen)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(pathOffsetSlot, -1)`
- **ctor** `setIntLE(timestampOffsetSlot, -1)`
- **ctor** `stringSize(this.timestamp)`
- **ctor** `stringTooLong("Timestamp", timestampLen, 4096000)`
- **method** `public TimestampedAssetReference()`
- **method** `public TimestampedAssetReference(@Nullable AssetPath path, @Nullable String timestamp)`
- **method** `public TimestampedAssetReference(@Nonnull TimestampedAssetReference other)`
- **method** `new TimestampedAssetReference()`
- **method** `new TimestampedAssetReference()`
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
- **ctor** `writeVarString(buf, this.timestamp, 4096000)`

