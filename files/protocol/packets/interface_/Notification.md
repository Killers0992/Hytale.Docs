# protocol/packets/interface_/Notification.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/Notification.java`

## Types

### class `Notification`

```java
public class Notification implements Packet /* */
```

#### Fields

- `Notification copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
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
- `ItemWithAllMetadata item`  
  _public_
- `int itemOffset`
- `int itemOffsetSlot`
- `ValidationResult itemResult`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `FormattedMessage message`  
  _public_
- `int messageOffset`
- `int messageOffsetSlot`
- `ValidationResult messageResult`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `Notification obj`
- `return obj`
- `Notification other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `FormattedMessage secondaryMessage`  
  _public_
- `int secondaryMessageOffset`
- `int secondaryMessageOffsetSlot`
- `ValidationResult secondaryMessageResult`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `NotificationStyle style`  
  _public_
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`

#### Methods / Constructors

- **method** `Notification clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos3)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `Notification deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **ctor** `deserialize(buf, varPos3)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 18 bytes")`
- **ctor** `error("Invalid offset for Message")`
- **ctor** `error("Offset out of bounds for Message")`
- **ctor** `error("Invalid offset for SecondaryMessage")`
- **ctor** `error("Offset out of bounds for SecondaryMessage")`
- **ctor** `error("Invalid offset for Icon")`
- **ctor** `error("Offset out of bounds for Icon")`
- **ctor** `error("Invalid string length for Icon")`
- **ctor** `error("Icon exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Icon")`
- **ctor** `error("Invalid offset for Item")`
- **ctor** `error("Offset out of bounds for Item")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `hash(new Object[] { this.message, this.secondaryMessage, this.icon, this.item, this.style })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.message != null)`
- **ctor** `if(this.secondaryMessage != null)`
- **ctor** `if(this.icon != null)`
- **ctor** `if(this.item != null)`
- **ctor** `if(messageOffset < 0)`
- **ctor** `if(secondaryMessageOffset < 0)`
- **ctor** `if(iconOffset < 0)`
- **ctor** `if(iconLen < 0)`
- **ctor** `if(iconLen > 4096000)`
- **ctor** `if(itemOffset < 0)`
- **ctor** `if(obj instanceof Notification)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Icon", iconLen)`
- **method** `public Notification(@Nullable FormattedMessage message, @Nullable FormattedMessage secondaryMessage, @Nullable String icon, @Nullable ItemWithAllMetadata item, @Nonnull NotificationStyle style)`
- **method** `public Notification(@Nonnull Notification other)`
- **method** `new Notification()`
- **method** `new Notification()`
- **method** `public Notification()`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(messageOffsetSlot, -1)`
- **ctor** `setIntLE(secondaryMessageOffsetSlot, -1)`
- **ctor** `setIntLE(iconOffsetSlot, -1)`
- **ctor** `setIntLE(itemOffsetSlot, -1)`
- **ctor** `stringSize(this.icon)`
- **ctor** `stringTooLong("Icon", iconLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.icon, 4096000)`

