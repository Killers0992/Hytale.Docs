# protocol/packets/setup/ServerTags.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/setup/ServerTags.java`

## Types

### class `ServerTags`

```java
public class ServerTags implements Packet /* */
```

#### Fields

- `ServerTags copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `String key`
- `int keyLen`
- `int keyLen`
- `int keyVarLen`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ServerTags obj`
- `return obj`
- `ServerTags other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `Integer> tags`
- `int tagsCount`
- `< tagsCount`
- `int tagsCount`
- `< tagsCount`
- `int tagsSize`
- `return true`
- `int val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ServerTags clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ServerTags deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `dictionaryTooLarge("Tags", tagsCount, 4096000)`
- **ctor** `duplicateKey("tags", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.tags, other.tags)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid dictionary count for Tags")`
- **ctor** `error("Tags exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `for(int i = 0; i < tagsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < tagsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(pos)`
- **ctor** `hash(new Object[] { this.tags })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.tags != null)`
- **ctor** `if(this.tags != null)`
- **ctor** `if(tagsCount < 0)`
- **ctor** `if(tagsCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(obj instanceof ServerTags)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Tags", tagsCount)`
- **ctor** `negativeLength("key", keyLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public ServerTags()`
- **method** `public ServerTags(@Nullable Map<String, Integer> tags)`
- **method** `public ServerTags(@Nonnull ServerTags other)`
- **method** `new ServerTags()`
- **method** `new ServerTags()`
- **ctor** `size(tagsCount)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`

