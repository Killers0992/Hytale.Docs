# protocol/packets/assets/UpdateResourceTypes.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateResourceTypes.java`

## Types

### class `UpdateResourceTypes`

```java
public class UpdateResourceTypes implements Packet
```

#### Fields

- `UpdateResourceTypes copy`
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
- `ResourceType> m`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateResourceTypes obj`
- `return obj`
- `UpdateResourceTypes other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `ResourceType> resourceTypes`
- `int resourceTypesCount`
- `< resourceTypesCount`
- `int resourceTypesCount`
- `< resourceTypesCount`
- `int resourceTypesSize`
- `int size`
- `return size`
- `int sl`
- `return true`
- `UpdateType type`  
  _public_
- `ResourceType val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateResourceTypes clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateResourceTypes deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("ResourceTypes", resourceTypesCount, 4096000)`
- **ctor** `duplicateKey("resourceTypes", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid dictionary count for ResourceTypes")`
- **ctor** `error("ResourceTypes exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < resourceTypesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < resourceTypesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.type, this.resourceTypes })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.resourceTypes != null)`
- **ctor** `if(this.resourceTypes != null)`
- **ctor** `if(resourceTypesCount < 0)`
- **ctor** `if(resourceTypesCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(this.resourceTypes != null)`
- **ctor** `if(obj instanceof UpdateResourceTypes)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ResourceTypes", resourceTypesCount)`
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
- **ctor** `size(resourceTypesCount)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **method** `public UpdateResourceTypes(@Nonnull UpdateType type, @Nullable Map<String, ResourceType> resourceTypes)`
- **method** `public UpdateResourceTypes(@Nonnull UpdateResourceTypes other)`
- **method** `new UpdateResourceTypes()`
- **method** `new UpdateResourceTypes()`
- **method** `public UpdateResourceTypes()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`

