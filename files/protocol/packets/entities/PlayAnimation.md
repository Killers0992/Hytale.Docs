# protocol/packets/entities/PlayAnimation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/entities/PlayAnimation.java`

## Types

### class `PlayAnimation`

```java
public class PlayAnimation implements Packet /* */
```

#### Fields

- `String animationId`  
  _public_
- `int animationIdLen`
- `int animationIdLen`
- `int animationIdOffset`
- `int animationIdOffsetSlot`
- `PlayAnimation copy`
- `return copy`
- `int entityId`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `String itemAnimationsId`  
  _public_
- `int itemAnimationsIdLen`
- `int itemAnimationsIdLen`
- `int itemAnimationsIdOffset`
- `int itemAnimationsIdOffsetSlot`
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
- `PlayAnimation obj`
- `return obj`
- `PlayAnimation other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `AnimationSlot slot`  
  _public_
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

- **method** `PlayAnimation clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `PlayAnimation deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 14 bytes")`
- **ctor** `error("Invalid offset for ItemAnimationsId")`
- **ctor** `error("Offset out of bounds for ItemAnimationsId")`
- **ctor** `error("Invalid string length for ItemAnimationsId")`
- **ctor** `error("ItemAnimationsId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ItemAnimationsId")`
- **ctor** `error("Invalid offset for AnimationId")`
- **ctor** `error("Offset out of bounds for AnimationId")`
- **ctor** `error("Invalid string length for AnimationId")`
- **ctor** `error("AnimationId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading AnimationId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.itemAnimationsId != null)`
- **ctor** `if(this.animationId != null)`
- **ctor** `if(itemAnimationsIdOffset < 0)`
- **ctor** `if(itemAnimationsIdLen < 0)`
- **ctor** `if(itemAnimationsIdLen > 4096000)`
- **ctor** `if(animationIdOffset < 0)`
- **ctor** `if(animationIdLen < 0)`
- **ctor** `if(animationIdLen > 4096000)`
- **ctor** `if(obj instanceof PlayAnimation)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ItemAnimationsId", itemAnimationsIdLen)`
- **ctor** `negativeLength("AnimationId", animationIdLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `public PlayAnimation(int entityId, @Nullable String itemAnimationsId, @Nullable String animationId, @Nonnull AnimationSlot slot)`
- **method** `public PlayAnimation(@Nonnull PlayAnimation other)`
- **method** `new PlayAnimation()`
- **method** `new PlayAnimation()`
- **method** `public PlayAnimation()`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(itemAnimationsIdOffsetSlot, -1)`
- **ctor** `setIntLE(animationIdOffsetSlot, -1)`
- **ctor** `stringSize(this.itemAnimationsId)`
- **ctor** `stringSize(this.animationId)`
- **ctor** `stringTooLong("ItemAnimationsId", itemAnimationsIdLen, 4096000)`
- **ctor** `stringTooLong("AnimationId", animationIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.entityId)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.itemAnimationsId, 4096000)`
- **ctor** `writeVarString(buf, this.animationId, 4096000)`

