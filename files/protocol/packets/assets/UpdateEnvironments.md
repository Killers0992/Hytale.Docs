# protocol/packets/assets/UpdateEnvironments.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateEnvironments.java`

## Types

### class `UpdateEnvironments`

```java
public class UpdateEnvironments implements Packet
```

#### Fields

- `UpdateEnvironments copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `WorldEnvironment> environments`
- `int environmentsCount`
- `< environmentsCount`
- `int environmentsCount`
- `< environmentsCount`
- `int environmentsSize`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int key`
- `WorldEnvironment> m`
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
- `UpdateEnvironments obj`
- `return obj`
- `UpdateEnvironments other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `boolean rebuildMapGeometry`  
  _public_
- `int size`
- `return size`
- `return true`
- `UpdateType type`  
  _public_
- `WorldEnvironment val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateEnvironments clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateEnvironments deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("Environments", environmentsCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 7 bytes")`
- **ctor** `error("Invalid dictionary count for Environments")`
- **ctor** `error("Environments exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < environmentsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < environmentsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.environments != null)`
- **ctor** `if(this.environments != null)`
- **ctor** `if(environmentsCount < 0)`
- **ctor** `if(environmentsCount > 4096000)`
- **ctor** `if(this.environments != null)`
- **ctor** `if(obj instanceof UpdateEnvironments)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Environments", environmentsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(environmentsCount)`
- **method** `public UpdateEnvironments(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, WorldEnvironment> environments, boolean rebuildMapGeometry)`
- **method** `public UpdateEnvironments(@Nonnull UpdateEnvironments other)`
- **method** `new UpdateEnvironments()`
- **method** `new UpdateEnvironments()`
- **method** `public UpdateEnvironments()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.rebuildMapGeometry ? 1 : 0)`
- **ctor** `writeIntLE(this.maxId)`

