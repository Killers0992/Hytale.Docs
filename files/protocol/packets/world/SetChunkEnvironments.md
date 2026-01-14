# protocol/packets/world/SetChunkEnvironments.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/SetChunkEnvironments.java`

## Types

### class `SetChunkEnvironments`

```java
public class SetChunkEnvironments implements Packet
```

#### Fields

- `int arrLen`
- `SetChunkEnvironments copy`
- `return copy`
- `byte[] environments`  
  _public_
- `int environmentsCount`
- `< environmentsCount`
- `int environmentsCount`
- `int environmentsVarLen`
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
- `SetChunkEnvironments obj`
- `return obj`
- `SetChunkEnvironments other`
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
- `int z`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("Environments", environmentsCount, 4096000)`
- **ctor** `arrayTooLong("Environments", this.environments.length, 4096000)`
- **method** `SetChunkEnvironments clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetChunkEnvironments deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid array count for Environments")`
- **ctor** `error("Environments exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Environments")`
- **ctor** `for(int i = 0; i < environmentsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(pos + i * 1)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.x)`
- **ctor** `hashCode(this.z)`
- **ctor** `hashCode(this.environments)`
- **ctor** `if(this.environments != null)`
- **ctor** `if(environmentsCount < 0)`
- **ctor** `if(environmentsCount > 4096000)`
- **ctor** `if(obj instanceof SetChunkEnvironments)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Environments", environmentsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetChunkEnvironments()`
- **method** `public SetChunkEnvironments(int x, int z, @Nullable byte[] environments)`
- **method** `public SetChunkEnvironments(@Nonnull SetChunkEnvironments other)`
- **method** `new SetChunkEnvironments()`
- **method** `new SetChunkEnvironments()`
- **ctor** `size(environmentsCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.environments.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.z)`

