# protocol/packets/assets/UpdateRepulsionConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateRepulsionConfig.java`

## Types

### class `UpdateRepulsionConfig`

```java
public class UpdateRepulsionConfig implements Packet
```

#### Fields

- `UpdateRepulsionConfig copy`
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
- `int key`
- `RepulsionConfig> m`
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
- `UpdateRepulsionConfig obj`
- `return obj`
- `UpdateRepulsionConfig other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `RepulsionConfig> repulsionConfigs`
- `int repulsionConfigsCount`
- `< repulsionConfigsCount`
- `int repulsionConfigsCount`
- `< repulsionConfigsCount`
- `int size`
- `return size`
- `return true`
- `UpdateType type`  
  _public_
- `RepulsionConfig val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateRepulsionConfig clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeSize()`  
  _public_
- **method** `UpdateRepulsionConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("RepulsionConfigs", repulsionConfigsCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid dictionary count for RepulsionConfigs")`
- **ctor** `error("RepulsionConfigs exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < repulsionConfigsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < repulsionConfigsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.repulsionConfigs != null)`
- **ctor** `if(repulsionConfigsCount < 0)`
- **ctor** `if(repulsionConfigsCount > 4096000)`
- **ctor** `if(this.repulsionConfigs != null)`
- **ctor** `if(obj instanceof UpdateRepulsionConfig)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("RepulsionConfigs", repulsionConfigsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(repulsionConfigsCount)`
- **method** `public UpdateRepulsionConfig(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, RepulsionConfig> repulsionConfigs)`
- **method** `public UpdateRepulsionConfig(@Nonnull UpdateRepulsionConfig other)`
- **method** `new UpdateRepulsionConfig()`
- **method** `new UpdateRepulsionConfig()`
- **method** `public UpdateRepulsionConfig()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.maxId)`

