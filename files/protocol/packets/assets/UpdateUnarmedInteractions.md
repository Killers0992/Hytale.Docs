# protocol/packets/assets/UpdateUnarmedInteractions.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateUnarmedInteractions.java`

## Types

### class `UpdateUnarmedInteractions`

```java
public class UpdateUnarmedInteractions implements Packet
```

#### Fields

- `UpdateUnarmedInteractions copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `Integer> interactions`
- `int interactionsCount`
- `< interactionsCount`
- `int interactionsCount`
- `< interactionsCount`
- `boolean IS_COMPRESSED`  
  _final_
- `InteractionType key`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateUnarmedInteractions obj`
- `return obj`
- `UpdateUnarmedInteractions other`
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
- `int val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateUnarmedInteractions clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateUnarmedInteractions deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `dictionaryTooLarge("Interactions", interactionsCount, 4096000)`
- **ctor** `duplicateKey("interactions", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid dictionary count for Interactions")`
- **ctor** `error("Interactions exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `for(int i = 0; i < interactionsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < interactionsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(pos)`
- **ctor** `hash(new Object[] { this.type, this.interactions })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.interactions != null)`
- **ctor** `if(interactionsCount < 0)`
- **ctor** `if(interactionsCount > 4096000)`
- **ctor** `if(obj instanceof UpdateUnarmedInteractions)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Interactions", interactionsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(interactionsCount)`
- **method** `public UpdateUnarmedInteractions(@Nonnull UpdateType type, @Nullable Map<InteractionType, Integer> interactions)`
- **method** `public UpdateUnarmedInteractions(@Nonnull UpdateUnarmedInteractions other)`
- **method** `new UpdateUnarmedInteractions()`
- **method** `new UpdateUnarmedInteractions()`
- **method** `public UpdateUnarmedInteractions()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`

