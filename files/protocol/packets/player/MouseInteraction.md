# protocol/packets/player/MouseInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/MouseInteraction.java`

## Types

### class `MouseInteraction`

```java
public class MouseInteraction implements Packet
```

#### Fields

- `int activeSlot`  
  _public_
- `long clientTimestamp`  
  _public_
- `MouseInteraction copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `String itemInHandId`  
  _public_
- `int itemInHandIdLen`
- `int itemInHandIdLen`
- `int itemInHandIdOffset`
- `int itemInHandIdOffsetSlot`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `MouseButtonEvent mouseButton`  
  _public_
- `MouseMotionEvent mouseMotion`  
  _public_
- `int mouseMotionOffset`
- `int mouseMotionOffsetSlot`
- `ValidationResult mouseMotionResult`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `MouseInteraction obj`
- `return obj`
- `MouseInteraction other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `Vector2f screenPoint`  
  _public_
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
- `WorldInteraction worldInteraction`  
  _public_

#### Methods / Constructors

- **method** `MouseInteraction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `MouseInteraction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 13)`
- **ctor** `deserialize(buf, offset + 21)`
- **ctor** `deserialize(buf, offset + 24)`
- **ctor** `deserialize(buf, varPos1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 52 bytes")`
- **ctor** `error("Invalid offset for ItemInHandId")`
- **ctor** `error("Offset out of bounds for ItemInHandId")`
- **ctor** `error("Invalid string length for ItemInHandId")`
- **ctor** `error("ItemInHandId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ItemInHandId")`
- **ctor** `error("Invalid offset for MouseMotion")`
- **ctor** `error("Offset out of bounds for MouseMotion")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 44)`
- **ctor** `getIntLE(offset + 48)`
- **ctor** `getIntLE(offset + 44)`
- **ctor** `getIntLE(offset + 48)`
- **ctor** `getIntLE(offset + 44)`
- **ctor** `getIntLE(offset + 48)`
- **ctor** `getLongLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.screenPoint != null)`
- **ctor** `if(this.mouseButton != null)`
- **ctor** `if(this.worldInteraction != null)`
- **ctor** `if(this.itemInHandId != null)`
- **ctor** `if(this.mouseMotion != null)`
- **ctor** `if(itemInHandIdOffset < 0)`
- **ctor** `if(itemInHandIdLen < 0)`
- **ctor** `if(itemInHandIdLen > 4096000)`
- **ctor** `if(mouseMotionOffset < 0)`
- **ctor** `if(obj instanceof MouseInteraction)`
- **ctor** `length(buffer, pos)`
- **method** `public MouseInteraction(long clientTimestamp, int activeSlot, @Nullable String itemInHandId, @Nullable Vector2f screenPoint, @Nullable MouseButtonEvent mouseButton, @Nullable MouseMotionEvent mouseMotion, @Nullable WorldInteraction worldInteraction)`
- **method** `public MouseInteraction()`
- **method** `public MouseInteraction(@Nonnull MouseInteraction other)`
- **method** `new MouseInteraction()`
- **method** `new MouseInteraction()`
- **ctor** `negativeLength("ItemInHandId", itemInHandIdLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(itemInHandIdOffsetSlot, -1)`
- **ctor** `setIntLE(mouseMotionOffsetSlot, -1)`
- **ctor** `stringSize(this.itemInHandId)`
- **ctor** `stringTooLong("ItemInHandId", itemInHandIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.activeSlot)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeLongLE(this.clientTimestamp)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.itemInHandId, 4096000)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(3)`
- **ctor** `writeZero(20)`

