# protocol/packets/interface_/RemoveFromServerPlayerList.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/RemoveFromServerPlayerList.java`

## Types

### class `RemoveFromServerPlayerList`

```java
public class RemoveFromServerPlayerList implements Packet
```

#### Fields

- `int arrLen`
- `RemoveFromServerPlayerList copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `RemoveFromServerPlayerList obj`
- `return obj`
- `RemoveFromServerPlayerList other`
- `int PACKET_ID`  
  _final_
- `UUID[] players`  
  _public_
- `int playersCount`
- `< playersCount`
- `int playersCount`
- `int playersVarLen`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("Players", playersCount, 4096000)`
- **ctor** `arrayTooLong("Players", this.players.length, 4096000)`
- **method** `RemoveFromServerPlayerList clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `RemoveFromServerPlayerList deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for Players")`
- **ctor** `error("Players exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Players")`
- **ctor** `for(int i = 0; i < playersCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.players != null)`
- **ctor** `if(playersCount < 0)`
- **ctor** `if(playersCount > 4096000)`
- **ctor** `if(obj instanceof RemoveFromServerPlayerList)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Players", playersCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readUUID(buf, pos + i * 16)`
- **method** `public RemoveFromServerPlayerList()`
- **method** `public RemoveFromServerPlayerList(@Nullable UUID[] players)`
- **method** `public RemoveFromServerPlayerList(@Nonnull RemoveFromServerPlayerList other)`
- **method** `new RemoveFromServerPlayerList()`
- **method** `new RemoveFromServerPlayerList()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(playersCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.players.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeUUID(buf, item)`

