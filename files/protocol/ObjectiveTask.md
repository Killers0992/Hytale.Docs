# protocol/ObjectiveTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ObjectiveTask.java`

## Types

### class `ObjectiveTask`

```java
public class ObjectiveTask
```

#### Fields

- `int completionNeeded`  
  _public_
- `ObjectiveTask copy`
- `return copy`
- `int currentCompletion`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ObjectiveTask obj`
- `return obj`
- `ObjectiveTask other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `String taskDescriptionKey`  
  _public_
- `int taskDescriptionKeyLen`
- `int taskDescriptionKeyLen`
- `int taskDescriptionKeyVarLen`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ObjectiveTask clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ObjectiveTask deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid string length for TaskDescriptionKey")`
- **ctor** `error("TaskDescriptionKey exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading TaskDescriptionKey")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(taskDescriptionKeyLen < 0)`
- **ctor** `if(taskDescriptionKeyLen > 4096000)`
- **ctor** `if(obj instanceof ObjectiveTask)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("TaskDescriptionKey", taskDescriptionKeyLen)`
- **method** `public ObjectiveTask()`
- **method** `public ObjectiveTask(@Nullable String taskDescriptionKey, int currentCompletion, int completionNeeded)`
- **method** `public ObjectiveTask(@Nonnull ObjectiveTask other)`
- **method** `new ObjectiveTask()`
- **method** `new ObjectiveTask()`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.taskDescriptionKey)`
- **ctor** `stringTooLong("TaskDescriptionKey", taskDescriptionKeyLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.currentCompletion)`
- **ctor** `writeIntLE(this.completionNeeded)`
- **ctor** `writeVarString(buf, this.taskDescriptionKey, 4096000)`

