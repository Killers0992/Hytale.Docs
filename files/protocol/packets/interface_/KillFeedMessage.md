# protocol/packets/interface_/KillFeedMessage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/KillFeedMessage.java`

## Types

### class `KillFeedMessage`

```java
public class KillFeedMessage implements Packet /* */
```

#### Fields

- `KillFeedMessage copy`
- `return copy`
- `FormattedMessage decedent`  
  _public_
- `int decedentOffset`
- `int decedentOffsetSlot`
- `ValidationResult decedentResult`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String icon`  
  _public_
- `int iconLen`
- `int iconLen`
- `int iconOffset`
- `int iconOffsetSlot`
- `boolean IS_COMPRESSED`  
  _final_
- `FormattedMessage killer`  
  _public_
- `int killerOffset`
- `int killerOffsetSlot`
- `ValidationResult killerResult`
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
- `KillFeedMessage obj`
- `return obj`
- `KillFeedMessage other`
- `int PACKET_ID`  
  _final_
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

- **method** `KillFeedMessage clone()`  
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
- **method** `KillFeedMessage deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for Killer")`
- **ctor** `error("Offset out of bounds for Killer")`
- **ctor** `error("Invalid offset for Decedent")`
- **ctor** `error("Offset out of bounds for Decedent")`
- **ctor** `error("Invalid offset for Icon")`
- **ctor** `error("Offset out of bounds for Icon")`
- **ctor** `error("Invalid string length for Icon")`
- **ctor** `error("Icon exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Icon")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `hash(new Object[] { this.killer, this.decedent, this.icon })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.killer != null)`
- **ctor** `if(this.decedent != null)`
- **ctor** `if(this.icon != null)`
- **ctor** `if(killerOffset < 0)`
- **ctor** `if(decedentOffset < 0)`
- **ctor** `if(iconOffset < 0)`
- **ctor** `if(iconLen < 0)`
- **ctor** `if(iconLen > 4096000)`
- **ctor** `if(obj instanceof KillFeedMessage)`
- **method** `public KillFeedMessage(@Nullable FormattedMessage killer, @Nullable FormattedMessage decedent, @Nullable String icon)`
- **method** `public KillFeedMessage()`
- **method** `public KillFeedMessage(@Nonnull KillFeedMessage other)`
- **method** `new KillFeedMessage()`
- **method** `new KillFeedMessage()`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Icon", iconLen)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(killerOffsetSlot, -1)`
- **ctor** `setIntLE(decedentOffsetSlot, -1)`
- **ctor** `setIntLE(iconOffsetSlot, -1)`
- **ctor** `stringSize(this.icon)`
- **ctor** `stringTooLong("Icon", iconLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.icon, 4096000)`

