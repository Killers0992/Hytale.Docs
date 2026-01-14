# protocol/Objective.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Objective.java`

## Types

### class `Objective`

```java
public class Objective
```

#### Fields

- `int arrLen`
- `< arrLen`
- `Objective copy`
- `return copy`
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
- `Objective obj`
- `return obj`
- `String objectiveDescriptionKey`  
  _public_
- `int objectiveDescriptionKeyLen`
- `int objectiveDescriptionKeyLen`
- `int objectiveDescriptionKeyOffset`
- `int objectiveDescriptionKeyOffsetSlot`
- `String objectiveLineId`  
  _public_
- `int objectiveLineIdLen`
- `int objectiveLineIdLen`
- `int objectiveLineIdOffset`
- `int objectiveLineIdOffsetSlot`
- `String objectiveTitleKey`  
  _public_
- `int objectiveTitleKeyLen`
- `int objectiveTitleKeyLen`
- `int objectiveTitleKeyOffset`
- `int objectiveTitleKeyOffsetSlot`
- `UUID objectiveUuid`  
  _public_
- `Objective other`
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
- `int sl`
- `int sl`
- `int sl`
- `int startPos`
- `ValidationResult structResult`
- `ObjectiveTask[] tasks`  
  _public_
- `int tasksCount`
- `< tasksCount`
- `int tasksCount`
- `< tasksCount`
- `int tasksOffset`
- `int tasksOffsetSlot`
- `int tasksSize`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`

#### Methods / Constructors

- **ctor** `arrayTooLong("Tasks", tasksCount, 4096000)`
- **ctor** `arrayTooLong("Tasks", this.tasks.length, 4096000)`
- **method** `Objective clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos3)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `Objective deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 33 bytes")`
- **ctor** `error("Invalid offset for ObjectiveTitleKey")`
- **ctor** `error("Offset out of bounds for ObjectiveTitleKey")`
- **ctor** `error("Invalid string length for ObjectiveTitleKey")`
- **ctor** `error("ObjectiveTitleKey exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ObjectiveTitleKey")`
- **ctor** `error("Invalid offset for ObjectiveDescriptionKey")`
- **ctor** `error("Offset out of bounds for ObjectiveDescriptionKey")`
- **ctor** `error("Invalid string length for ObjectiveDescriptionKey")`
- **ctor** `error("ObjectiveDescriptionKey exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ObjectiveDescriptionKey")`
- **ctor** `error("Invalid offset for ObjectiveLineId")`
- **ctor** `error("Offset out of bounds for ObjectiveLineId")`
- **ctor** `error("Invalid string length for ObjectiveLineId")`
- **ctor** `error("ObjectiveLineId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ObjectiveLineId")`
- **ctor** `error("Invalid offset for Tasks")`
- **ctor** `error("Offset out of bounds for Tasks")`
- **ctor** `error("Invalid array count for Tasks")`
- **ctor** `error("Tasks exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < tasksCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < tasksCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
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
- **ctor** `hashCode(this.objectiveUuid)`
- **ctor** `hashCode(this.objectiveTitleKey)`
- **ctor** `hashCode(this.objectiveDescriptionKey)`
- **ctor** `hashCode(this.objectiveLineId)`
- **ctor** `if(this.objectiveTitleKey != null)`
- **ctor** `if(this.objectiveDescriptionKey != null)`
- **ctor** `if(this.objectiveLineId != null)`
- **ctor** `if(this.tasks != null)`
- **ctor** `if(this.tasks != null)`
- **ctor** `if(objectiveTitleKeyOffset < 0)`
- **ctor** `if(objectiveTitleKeyLen < 0)`
- **ctor** `if(objectiveTitleKeyLen > 4096000)`
- **ctor** `if(objectiveDescriptionKeyOffset < 0)`
- **ctor** `if(objectiveDescriptionKeyLen < 0)`
- **ctor** `if(objectiveDescriptionKeyLen > 4096000)`
- **ctor** `if(objectiveLineIdOffset < 0)`
- **ctor** `if(objectiveLineIdLen < 0)`
- **ctor** `if(objectiveLineIdLen > 4096000)`
- **ctor** `if(tasksOffset < 0)`
- **ctor** `if(tasksCount < 0)`
- **ctor** `if(tasksCount > 4096000)`
- **ctor** `if(obj instanceof Objective)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buf, pos3)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ObjectiveTitleKey", objectiveTitleKeyLen)`
- **ctor** `negativeLength("ObjectiveDescriptionKey", objectiveDescriptionKeyLen)`
- **ctor** `negativeLength("ObjectiveLineId", objectiveLineIdLen)`
- **ctor** `negativeLength("Tasks", tasksCount)`
- **method** `public Objective(@Nonnull UUID objectiveUuid, @Nullable String objectiveTitleKey, @Nullable String objectiveDescriptionKey, @Nullable String objectiveLineId, @Nullable ObjectiveTask[] tasks)`
- **method** `public Objective(@Nonnull Objective other)`
- **method** `new Objective()`
- **method** `new Objective()`
- **method** `public Objective()`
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
- **ctor** `readUUID(buf, offset + 1)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(objectiveTitleKeyOffsetSlot, -1)`
- **ctor** `setIntLE(objectiveDescriptionKeyOffsetSlot, -1)`
- **ctor** `setIntLE(objectiveLineIdOffsetSlot, -1)`
- **ctor** `setIntLE(tasksOffsetSlot, -1)`
- **ctor** `stringSize(this.objectiveTitleKey)`
- **ctor** `stringSize(this.objectiveDescriptionKey)`
- **ctor** `stringSize(this.objectiveLineId)`
- **ctor** `stringTooLong("ObjectiveTitleKey", objectiveTitleKeyLen, 4096000)`
- **ctor** `stringTooLong("ObjectiveDescriptionKey", objectiveDescriptionKeyLen, 4096000)`
- **ctor** `stringTooLong("ObjectiveLineId", objectiveLineIdLen, 4096000)`
- **method** `new UUID(0L, 0L)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.tasks.length)`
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
- **ctor** `writeUUID(buf, this.objectiveUuid)`
- **ctor** `writeVarString(buf, this.objectiveTitleKey, 4096000)`
- **ctor** `writeVarString(buf, this.objectiveDescriptionKey, 4096000)`
- **ctor** `writeVarString(buf, this.objectiveLineId, 4096000)`

