# protocol/InteractionRules.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/InteractionRules.java`

## Types

### class `InteractionRules`

```java
public class InteractionRules
```

#### Fields

- `int arrLen`
- `int arrLen`
- `int arrLen`
- `int arrLen`
- `InteractionType[] blockedBy`  
  _public_
- `int blockedByBypassIndex`  
  _public_
- `int blockedByCount`
- `< blockedByCount`
- `int blockedByCount`
- `int blockedByOffset`
- `int blockedByOffsetSlot`
- `InteractionType[] blocking`  
  _public_
- `int blockingBypassIndex`  
  _public_
- `int blockingCount`
- `< blockingCount`
- `int blockingCount`
- `int blockingOffset`
- `int blockingOffsetSlot`
- `InteractionRules copy`
- `return copy`
- `int elemPos`
- `int elemPos`
- `int elemPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `InteractionType[] interruptedBy`  
  _public_
- `int interruptedByBypassIndex`  
  _public_
- `int interruptedByCount`
- `< interruptedByCount`
- `int interruptedByCount`
- `int interruptedByOffset`
- `int interruptedByOffsetSlot`
- `InteractionType[] interrupting`  
  _public_
- `int interruptingBypassIndex`  
  _public_
- `int interruptingCount`
- `< interruptingCount`
- `int interruptingCount`
- `int interruptingOffset`
- `int interruptingOffsetSlot`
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
- `InteractionRules obj`
- `return obj`
- `InteractionRules other`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `int result`
- `return result`
- `int size`
- `return size`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`

#### Methods / Constructors

- **ctor** `arrayTooLong("BlockedBy", blockedByCount, 4096000)`
- **ctor** `arrayTooLong("Blocking", blockingCount, 4096000)`
- **ctor** `arrayTooLong("InterruptedBy", interruptedByCount, 4096000)`
- **ctor** `arrayTooLong("Interrupting", interruptingCount, 4096000)`
- **ctor** `arrayTooLong("BlockedBy", this.blockedBy.length, 4096000)`
- **ctor** `arrayTooLong("Blocking", this.blocking.length, 4096000)`
- **ctor** `arrayTooLong("InterruptedBy", this.interruptedBy.length, 4096000)`
- **ctor** `arrayTooLong("Interrupting", this.interrupting.length, 4096000)`
- **method** `InteractionRules clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `InteractionRules deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 33 bytes")`
- **ctor** `error("Invalid offset for BlockedBy")`
- **ctor** `error("Offset out of bounds for BlockedBy")`
- **ctor** `error("Invalid array count for BlockedBy")`
- **ctor** `error("BlockedBy exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading BlockedBy")`
- **ctor** `error("Invalid offset for Blocking")`
- **ctor** `error("Offset out of bounds for Blocking")`
- **ctor** `error("Invalid array count for Blocking")`
- **ctor** `error("Blocking exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Blocking")`
- **ctor** `error("Invalid offset for InterruptedBy")`
- **ctor** `error("Offset out of bounds for InterruptedBy")`
- **ctor** `error("Invalid array count for InterruptedBy")`
- **ctor** `error("InterruptedBy exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading InterruptedBy")`
- **ctor** `error("Invalid offset for Interrupting")`
- **ctor** `error("Offset out of bounds for Interrupting")`
- **ctor** `error("Invalid array count for Interrupting")`
- **ctor** `error("Interrupting exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Interrupting")`
- **ctor** `for(int i = 0; i < blockedByCount; i++)`
- **ctor** `for(int i = 0; i < blockingCount; i++)`
- **ctor** `for(int i = 0; i < interruptedByCount; i++)`
- **ctor** `for(int i = 0; i < interruptingCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 29)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 29)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 29)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.blockedByBypassIndex)`
- **ctor** `hashCode(this.blockingBypassIndex)`
- **ctor** `hashCode(this.interruptedByBypassIndex)`
- **ctor** `hashCode(this.interruptingBypassIndex)`
- **ctor** `if(this.blockedBy != null)`
- **ctor** `if(this.blocking != null)`
- **ctor** `if(this.interruptedBy != null)`
- **ctor** `if(this.interrupting != null)`
- **ctor** `if(blockedByOffset < 0)`
- **ctor** `if(blockedByCount < 0)`
- **ctor** `if(blockedByCount > 4096000)`
- **ctor** `if(blockingOffset < 0)`
- **ctor** `if(blockingCount < 0)`
- **ctor** `if(blockingCount > 4096000)`
- **ctor** `if(interruptedByOffset < 0)`
- **ctor** `if(interruptedByCount < 0)`
- **ctor** `if(interruptedByCount > 4096000)`
- **ctor** `if(interruptingOffset < 0)`
- **ctor** `if(interruptingCount < 0)`
- **ctor** `if(interruptingCount > 4096000)`
- **ctor** `if(obj instanceof InteractionRules)`
- **method** `public InteractionRules()`
- **method** `public InteractionRules(@Nullable InteractionType[] blockedBy, @Nullable InteractionType[] blocking, @Nullable InteractionType[] interruptedBy, @Nullable InteractionType[] interrupting, int blockedByBypassIndex, int blockingBypassIndex, int interruptedByBypassIndex, int interruptingBypassIndex)`
- **method** `public InteractionRules(@Nonnull InteractionRules other)`
- **method** `new InteractionRules()`
- **method** `new InteractionRules()`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("BlockedBy", blockedByCount)`
- **ctor** `negativeLength("Blocking", blockingCount)`
- **ctor** `negativeLength("InterruptedBy", interruptedByCount)`
- **ctor** `negativeLength("Interrupting", interruptingCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(blockedByOffsetSlot, -1)`
- **ctor** `setIntLE(blockingOffsetSlot, -1)`
- **ctor** `setIntLE(interruptedByOffsetSlot, -1)`
- **ctor** `setIntLE(interruptingOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.blockedBy.length)`
- **ctor** `write(buf, this.blocking.length)`
- **ctor** `write(buf, this.interruptedBy.length)`
- **ctor** `write(buf, this.interrupting.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.blockedByBypassIndex)`
- **ctor** `writeIntLE(this.blockingBypassIndex)`
- **ctor** `writeIntLE(this.interruptedByBypassIndex)`
- **ctor** `writeIntLE(this.interruptingBypassIndex)`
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

