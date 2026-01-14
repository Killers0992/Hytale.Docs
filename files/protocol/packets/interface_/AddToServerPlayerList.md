# protocol/packets/interface_/AddToServerPlayerList.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/AddToServerPlayerList.java`

## Types

### class `AddToServerPlayerList`

```java
public class AddToServerPlayerList implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `AddToServerPlayerList copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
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
- `AddToServerPlayerList obj`
- `return obj`
- `AddToServerPlayerList other`
- `int PACKET_ID`  
  _final_
- `ServerPlayerListPlayer[] players`  
  _public_
- `int playersCount`
- `< playersCount`
- `int playersCount`
- `< playersCount`
- `int playersSize`
- `int playersVarLen`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `ValidationResult structResult`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AddToServerPlayerList()`
- **method** `public AddToServerPlayerList(@Nullable ServerPlayerListPlayer[] players)`
- **method** `public AddToServerPlayerList(@Nonnull AddToServerPlayerList other)`
- **method** `new AddToServerPlayerList()`
- **method** `new AddToServerPlayerList()`
- **ctor** `arrayTooLong("Players", playersCount, 4096000)`
- **ctor** `arrayTooLong("Players", this.players.length, 4096000)`
- **method** `AddToServerPlayerList clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `AddToServerPlayerList deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for Players")`
- **ctor** `error("Players exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < playersCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < playersCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.players != null)`
- **ctor** `if(this.players != null)`
- **ctor** `if(playersCount < 0)`
- **ctor** `if(playersCount > 4096000)`
- **ctor** `if(obj instanceof AddToServerPlayerList)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Players", playersCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(playersCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.players.length)`
- **ctor** `writeByte(nullBits)`

