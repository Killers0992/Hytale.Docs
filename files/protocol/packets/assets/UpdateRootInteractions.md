# protocol/packets/assets/UpdateRootInteractions.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateRootInteractions.java`

## Types

### class `UpdateRootInteractions`

```java
public class UpdateRootInteractions implements Packet
```

#### Fields

- `UpdateRootInteractions copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `RootInteraction> interactions`
- `int interactionsCount`
- `< interactionsCount`
- `int interactionsCount`
- `< interactionsCount`
- `int interactionsSize`
- `boolean IS_COMPRESSED`  
  _final_
- `int key`
- `RootInteraction> m`
- `int MAX_SIZE`  
  _final_
- `int maxId`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateRootInteractions obj`
- `return obj`
- `UpdateRootInteractions other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `UpdateType type`  
  _public_
- `RootInteraction val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateRootInteractions clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateRootInteractions deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("Interactions", interactionsCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid dictionary count for Interactions")`
- **ctor** `error("Interactions exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < interactionsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < interactionsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.interactions != null)`
- **ctor** `if(this.interactions != null)`
- **ctor** `if(interactionsCount < 0)`
- **ctor** `if(interactionsCount > 4096000)`
- **ctor** `if(this.interactions != null)`
- **ctor** `if(obj instanceof UpdateRootInteractions)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Interactions", interactionsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(interactionsCount)`
- **method** `public UpdateRootInteractions(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, RootInteraction> interactions)`
- **method** `public UpdateRootInteractions(@Nonnull UpdateRootInteractions other)`
- **method** `new UpdateRootInteractions()`
- **method** `new UpdateRootInteractions()`
- **method** `public UpdateRootInteractions()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.maxId)`

