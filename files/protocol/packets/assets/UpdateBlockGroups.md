# protocol/packets/assets/UpdateBlockGroups.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateBlockGroups.java`

## Types

### class `UpdateBlockGroups`

```java
public class UpdateBlockGroups implements Packet
```

#### Fields

- `UpdateBlockGroups copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `BlockGroup> groups`
- `int groupsCount`
- `< groupsCount`
- `int groupsCount`
- `< groupsCount`
- `int groupsSize`
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `String key`
- `int keyLen`
- `int keyLen`
- `int keyVarLen`
- `BlockGroup> m`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateBlockGroups obj`
- `return obj`
- `UpdateBlockGroups other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `return true`
- `UpdateType type`  
  _public_
- `BlockGroup val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateBlockGroups clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateBlockGroups deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("Groups", groupsCount, 4096000)`
- **ctor** `duplicateKey("groups", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid dictionary count for Groups")`
- **ctor** `error("Groups exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < groupsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < groupsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.type, this.groups })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.groups != null)`
- **ctor** `if(this.groups != null)`
- **ctor** `if(groupsCount < 0)`
- **ctor** `if(groupsCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(this.groups != null)`
- **ctor** `if(obj instanceof UpdateBlockGroups)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Groups", groupsCount)`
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
- **ctor** `serialize(buf)`
- **ctor** `size(groupsCount)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **method** `public UpdateBlockGroups(@Nonnull UpdateType type, @Nullable Map<String, BlockGroup> groups)`
- **method** `public UpdateBlockGroups(@Nonnull UpdateBlockGroups other)`
- **method** `new UpdateBlockGroups()`
- **method** `new UpdateBlockGroups()`
- **method** `public UpdateBlockGroups()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`

