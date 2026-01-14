# protocol/packets/interaction/PlayInteractionFor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interaction/PlayInteractionFor.java`

## Types

### class `PlayInteractionFor`

```java
public class PlayInteractionFor implements Packet /* */
```

#### Fields

- `boolean cancel`  
  _public_
- `int chainId`  
  _public_
- `PlayInteractionFor copy`
- `return copy`
- `int entityId`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `ForkedChainId forkedId`  
  _public_
- `int forkedIdOffset`
- `int forkedIdOffsetSlot`
- `ValidationResult forkedIdResult`
- `String interactedItemId`  
  _public_
- `int interactedItemIdLen`
- `int interactedItemIdLen`
- `int interactedItemIdOffset`
- `int interactedItemIdOffsetSlot`
- `int interactionId`  
  _public_
- `InteractionType interactionType`  
  _public_
- `boolean IS_COMPRESSED`  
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
- `PlayInteractionFor obj`
- `return obj`
- `int operationIndex`  
  _public_
- `PlayInteractionFor other`
- `int PACKET_ID`  
  _final_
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

- **method** `PlayInteractionFor clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `PlayInteractionFor deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 27 bytes")`
- **ctor** `error("Invalid offset for ForkedId")`
- **ctor** `error("Offset out of bounds for ForkedId")`
- **ctor** `error("Invalid offset for InteractedItemId")`
- **ctor** `error("Offset out of bounds for InteractedItemId")`
- **ctor** `error("Invalid string length for InteractedItemId")`
- **ctor** `error("InteractedItemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading InteractedItemId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 23)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 23)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 23)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.forkedId != null)`
- **ctor** `if(this.interactedItemId != null)`
- **ctor** `if(forkedIdOffset < 0)`
- **ctor** `if(interactedItemIdOffset < 0)`
- **ctor** `if(interactedItemIdLen < 0)`
- **ctor** `if(interactedItemIdLen > 4096000)`
- **ctor** `if(obj instanceof PlayInteractionFor)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("InteractedItemId", interactedItemIdLen)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **method** `public PlayInteractionFor(int entityId, int chainId, @Nullable ForkedChainId forkedId, int operationIndex, int interactionId, @Nullable String interactedItemId, @Nonnull InteractionType interactionType, boolean cancel)`
- **method** `public PlayInteractionFor(@Nonnull PlayInteractionFor other)`
- **method** `new PlayInteractionFor()`
- **method** `new PlayInteractionFor()`
- **method** `public PlayInteractionFor()`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(forkedIdOffsetSlot, -1)`
- **ctor** `setIntLE(interactedItemIdOffsetSlot, -1)`
- **ctor** `stringSize(this.interactedItemId)`
- **ctor** `stringTooLong("InteractedItemId", interactedItemIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.cancel ? 1 : 0)`
- **ctor** `writeIntLE(this.entityId)`
- **ctor** `writeIntLE(this.chainId)`
- **ctor** `writeIntLE(this.operationIndex)`
- **ctor** `writeIntLE(this.interactionId)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.interactedItemId, 4096000)`

