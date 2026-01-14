# protocol/packets/interface_/ShowEventTitle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/ShowEventTitle.java`

## Types

### class `ShowEventTitle`

```java
public class ShowEventTitle implements Packet
```

#### Fields

- `ShowEventTitle copy`
- `return copy`
- `float duration`  
  _public_
- `float fadeInDuration`  
  _public_
- `float fadeOutDuration`  
  _public_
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
- `boolean isMajor`  
  _public_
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
- `ShowEventTitle obj`
- `return obj`
- `ShowEventTitle other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `FormattedMessage primaryTitle`  
  _public_
- `int primaryTitleOffset`
- `int primaryTitleOffsetSlot`
- `ValidationResult primaryTitleResult`
- `FormattedMessage secondaryTitle`  
  _public_
- `int secondaryTitleOffset`
- `int secondaryTitleOffsetSlot`
- `ValidationResult secondaryTitleResult`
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

- **method** `ShowEventTitle clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `ShowEventTitle deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos1)`
- **ctor** `deserialize(buf, varPos2)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 26 bytes")`
- **ctor** `error("Invalid offset for Icon")`
- **ctor** `error("Offset out of bounds for Icon")`
- **ctor** `error("Invalid string length for Icon")`
- **ctor** `error("Icon exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Icon")`
- **ctor** `error("Invalid offset for PrimaryTitle")`
- **ctor** `error("Offset out of bounds for PrimaryTitle")`
- **ctor** `error("Invalid offset for SecondaryTitle")`
- **ctor** `error("Offset out of bounds for SecondaryTitle")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getFloatLE(offset + 9)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.icon != null)`
- **ctor** `if(this.primaryTitle != null)`
- **ctor** `if(this.secondaryTitle != null)`
- **ctor** `if(iconOffset < 0)`
- **ctor** `if(iconLen < 0)`
- **ctor** `if(iconLen > 4096000)`
- **ctor** `if(primaryTitleOffset < 0)`
- **ctor** `if(secondaryTitleOffset < 0)`
- **ctor** `if(obj instanceof ShowEventTitle)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Icon", iconLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(iconOffsetSlot, -1)`
- **ctor** `setIntLE(primaryTitleOffsetSlot, -1)`
- **ctor** `setIntLE(secondaryTitleOffsetSlot, -1)`
- **method** `public ShowEventTitle(float fadeInDuration, float fadeOutDuration, float duration, @Nullable String icon, boolean isMajor, @Nullable FormattedMessage primaryTitle, @Nullable FormattedMessage secondaryTitle)`
- **method** `public ShowEventTitle()`
- **method** `public ShowEventTitle(@Nonnull ShowEventTitle other)`
- **method** `new ShowEventTitle()`
- **method** `new ShowEventTitle()`
- **ctor** `stringSize(this.icon)`
- **ctor** `stringTooLong("Icon", iconLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.isMajor ? 1 : 0)`
- **ctor** `writeFloatLE(this.fadeInDuration)`
- **ctor** `writeFloatLE(this.fadeOutDuration)`
- **ctor** `writeFloatLE(this.duration)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.icon, 4096000)`

