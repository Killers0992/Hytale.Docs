# protocol/packets/assets/UpdateInteractions.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateInteractions.java`

## Types

### class `UpdateInteractions`

```java
public class UpdateInteractions implements Packet
```

#### Fields

- `UpdateInteractions copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `Interaction> interactions`
- `int interactionsCount`
- `< interactionsCount`
- `int interactionsCount`
- `< interactionsCount`
- `int interactionsSize`
- `boolean IS_COMPRESSED`  
  _final_
- `int key`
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
- `UpdateInteractions obj`
- `return obj`
- `UpdateInteractions other`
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
- `Interaction val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateInteractions clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSizeWithTypeId()`
- **method** `UpdateInteractions deserialize(@Nonnull ByteBuf buf, int offset)`  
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
- **ctor** `if(obj instanceof UpdateInteractions)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Interactions", interactionsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serializeWithTypeId(buf)`
- **ctor** `size(interactionsCount)`
- **method** `public UpdateInteractions(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, Interaction> interactions)`
- **method** `public UpdateInteractions(@Nonnull UpdateInteractions other)`
- **method** `new UpdateInteractions()`
- **method** `new UpdateInteractions()`
- **method** `public UpdateInteractions()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.maxId)`

