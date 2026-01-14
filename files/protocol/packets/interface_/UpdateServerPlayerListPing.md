# protocol/packets/interface_/UpdateServerPlayerListPing.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/UpdateServerPlayerListPing.java`

## Types

### class `UpdateServerPlayerListPing`

```java
public class UpdateServerPlayerListPing implements Packet /* */
```

#### Fields

- `UpdateServerPlayerListPing copy`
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
- `UUID key`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateServerPlayerListPing obj`
- `return obj`
- `UpdateServerPlayerListPing other`
- `int PACKET_ID`  
  _final_
- `Integer> players`
- `int playersCount`
- `< playersCount`
- `int playersCount`
- `< playersCount`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `int val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateServerPlayerListPing clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateServerPlayerListPing deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `dictionaryTooLarge("Players", playersCount, 4096000)`
- **ctor** `duplicateKey("players", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.players, other.players)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid dictionary count for Players")`
- **ctor** `error("Players exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `for(int i = 0; i < playersCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < playersCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(pos)`
- **ctor** `hash(new Object[] { this.players })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.players != null)`
- **ctor** `if(playersCount < 0)`
- **ctor** `if(playersCount > 4096000)`
- **ctor** `if(obj instanceof UpdateServerPlayerListPing)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Players", playersCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readUUID(buf, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(playersCount)`
- **method** `public UpdateServerPlayerListPing()`
- **method** `public UpdateServerPlayerListPing(@Nullable Map<UUID, Integer> players)`
- **method** `public UpdateServerPlayerListPing(@Nonnull UpdateServerPlayerListPing other)`
- **method** `new UpdateServerPlayerListPing()`
- **method** `new UpdateServerPlayerListPing()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`

