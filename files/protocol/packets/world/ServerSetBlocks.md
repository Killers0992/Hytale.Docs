# protocol/packets/world/ServerSetBlocks.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/ServerSetBlocks.java`

## Types

### class `ServerSetBlocks`

```java
public class ServerSetBlocks implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `SetBlockCmd[] cmds`  
  _public_
- `int cmdsCount`
- `< cmdsCount`
- `int cmdsCount`
- `int cmdsVarLen`
- `ServerSetBlocks copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `ServerSetBlocks obj`
- `return obj`
- `ServerSetBlocks other`
- `int PACKET_ID`  
  _final_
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
- `int x`  
  _public_
- `int y`  
  _public_
- `int z`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("Cmds", cmdsCount, 4096000)`
- **ctor** `arrayTooLong("Cmds", this.cmds.length, 4096000)`
- **method** `ServerSetBlocks clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeSize()`  
  _public_
- **method** `ServerSetBlocks deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 12 bytes")`
- **ctor** `error("Invalid array count for Cmds")`
- **ctor** `error("Cmds exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Cmds")`
- **ctor** `for(int i = 0; i < cmdsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.x)`
- **ctor** `hashCode(this.y)`
- **ctor** `hashCode(this.z)`
- **ctor** `if(cmdsCount < 0)`
- **ctor** `if(cmdsCount > 4096000)`
- **ctor** `if(obj instanceof ServerSetBlocks)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Cmds", cmdsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `public ServerSetBlocks(int x, int y, int z, @Nonnull SetBlockCmd[] cmds)`
- **method** `public ServerSetBlocks(@Nonnull ServerSetBlocks other)`
- **method** `new ServerSetBlocks()`
- **method** `new ServerSetBlocks()`
- **method** `public ServerSetBlocks()`
- **ctor** `size(cmdsCount)`
- **ctor** `toArray(x$0 -> new SetBlockCmd[x$0])`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.cmds.length)`
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.y)`
- **ctor** `writeIntLE(this.z)`

