# protocol/EntityUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/EntityUpdate.java`

## Types

### class `EntityUpdate`

```java
public class EntityUpdate
```

#### Fields

- `int arrLen`
- `int arrLen`
- `< arrLen`
- `EntityUpdate copy`
- `return copy`
- `int elemPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int networkId`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `EntityUpdate obj`
- `return obj`
- `EntityUpdate other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `ComponentUpdateType[] removed`  
  _public_
- `int removedCount`
- `< removedCount`
- `int removedCount`
- `int removedOffset`
- `int removedOffsetSlot`
- `int result`
- `return result`
- `int size`
- `return size`
- `int startPos`
- `ValidationResult structResult`
- `return true`
- `ComponentUpdate[] updates`  
  _public_
- `int updatesCount`
- `< updatesCount`
- `int updatesCount`
- `< updatesCount`
- `int updatesOffset`
- `int updatesOffsetSlot`
- `int updatesSize`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("Removed", removedCount, 4096000)`
- **ctor** `arrayTooLong("Updates", updatesCount, 4096000)`
- **ctor** `arrayTooLong("Removed", this.removed.length, 4096000)`
- **ctor** `arrayTooLong("Updates", this.updates.length, 4096000)`
- **method** `EntityUpdate clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `EntityUpdate deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **method** `public EntityUpdate()`
- **method** `public EntityUpdate(int networkId, @Nullable ComponentUpdateType[] removed, @Nullable ComponentUpdate[] updates)`
- **method** `public EntityUpdate(@Nonnull EntityUpdate other)`
- **method** `new EntityUpdate()`
- **method** `new EntityUpdate()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for Removed")`
- **ctor** `error("Offset out of bounds for Removed")`
- **ctor** `error("Invalid array count for Removed")`
- **ctor** `error("Removed exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Removed")`
- **ctor** `error("Invalid offset for Updates")`
- **ctor** `error("Offset out of bounds for Updates")`
- **ctor** `error("Invalid array count for Updates")`
- **ctor** `error("Updates exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < removedCount; i++)`
- **ctor** `for(int i = 0; i < updatesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < updatesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.networkId)`
- **ctor** `if(this.removed != null)`
- **ctor** `if(this.updates != null)`
- **ctor** `if(this.updates != null)`
- **ctor** `if(removedOffset < 0)`
- **ctor** `if(removedCount < 0)`
- **ctor** `if(removedCount > 4096000)`
- **ctor** `if(updatesOffset < 0)`
- **ctor** `if(updatesCount < 0)`
- **ctor** `if(updatesCount > 4096000)`
- **ctor** `if(obj instanceof EntityUpdate)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Removed", removedCount)`
- **ctor** `negativeLength("Updates", updatesCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(removedOffsetSlot, -1)`
- **ctor** `setIntLE(updatesOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.removed.length)`
- **ctor** `write(buf, this.updates.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.networkId)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

