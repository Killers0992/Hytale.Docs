# protocol/packets/assets/UpdateProjectileConfigs.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateProjectileConfigs.java`

## Types

### class `UpdateProjectileConfigs`

```java
public class UpdateProjectileConfigs implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `ProjectileConfig> configs`
- `int configsCount`
- `< configsCount`
- `int configsCount`
- `< configsCount`
- `int configsOffset`
- `int configsOffsetSlot`
- `int configsSize`
- `UpdateProjectileConfigs copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `String key`
- `int keyLen`
- `int keyLen`
- `int keyVarLen`
- `ProjectileConfig> m`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateProjectileConfigs obj`
- `return obj`
- `UpdateProjectileConfigs other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `String[] removedConfigs`  
  _public_
- `int removedConfigsCount`
- `< removedConfigsCount`
- `int removedConfigsCount`
- `< removedConfigsCount`
- `int removedConfigsOffset`
- `int removedConfigsOffsetSlot`
- `int removedConfigsSize`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `int strLen`
- `int strLen`
- `int strVarLen`
- `return true`
- `UpdateType type`  
  _public_
- `ProjectileConfig val`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("RemovedConfigs", removedConfigsCount, 4096000)`
- **ctor** `arrayTooLong("RemovedConfigs", this.removedConfigs.length, 4096000)`
- **method** `UpdateProjectileConfigs clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateProjectileConfigs deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("Configs", configsCount, 4096000)`
- **ctor** `duplicateKey("configs", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 10 bytes")`
- **ctor** `error("Invalid offset for Configs")`
- **ctor** `error("Offset out of bounds for Configs")`
- **ctor** `error("Invalid dictionary count for Configs")`
- **ctor** `error("Configs exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Invalid offset for RemovedConfigs")`
- **ctor** `error("Offset out of bounds for RemovedConfigs")`
- **ctor** `error("Invalid array count for RemovedConfigs")`
- **ctor** `error("RemovedConfigs exceeds max length 4096000")`
- **ctor** `error("Invalid string length in RemovedConfigs")`
- **ctor** `error("Buffer overflow reading string in RemovedConfigs")`
- **ctor** `for(int i = 0; i < configsCount; i++)`
- **ctor** `for(int i = 0; i < removedConfigsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < configsCount; i++)`
- **ctor** `for(int i = 0; i < removedConfigsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.type)`
- **ctor** `hashCode(this.configs)`
- **ctor** `if(this.removedConfigs != null)`
- **ctor** `if(this.configs != null)`
- **ctor** `if(this.removedConfigs != null)`
- **ctor** `if(configsOffset < 0)`
- **ctor** `if(configsCount < 0)`
- **ctor** `if(configsCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(removedConfigsOffset < 0)`
- **ctor** `if(removedConfigsCount < 0)`
- **ctor** `if(removedConfigsCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(this.configs != null)`
- **ctor** `if(obj instanceof UpdateProjectileConfigs)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, dictPos)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Configs", configsCount)`
- **ctor** `negativeLength("key", keyLen)`
- **ctor** `negativeLength("RemovedConfigs", removedConfigsCount)`
- **ctor** `negativeLength("removedConfigs[" + i + "]", strLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, dictPos)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, dictPos)`
- **ctor** `readVarString(buf, elemPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(configsOffsetSlot, -1)`
- **ctor** `setIntLE(removedConfigsOffsetSlot, -1)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **ctor** `stringTooLong("removedConfigs[" + i + "]", strLen, 4096000)`
- **method** `public UpdateProjectileConfigs(@Nonnull UpdateType type, @Nullable Map<String, ProjectileConfig> configs, @Nullable String[] removedConfigs)`
- **method** `public UpdateProjectileConfigs(@Nonnull UpdateProjectileConfigs other)`
- **method** `new UpdateProjectileConfigs()`
- **method** `new UpdateProjectileConfigs()`
- **method** `public UpdateProjectileConfigs()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.removedConfigs.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, item, 4096000)`

