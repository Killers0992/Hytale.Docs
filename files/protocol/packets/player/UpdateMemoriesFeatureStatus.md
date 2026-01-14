# protocol/packets/player/UpdateMemoriesFeatureStatus.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/UpdateMemoriesFeatureStatus.java`

## Types

### class `UpdateMemoriesFeatureStatus`

```java
public class UpdateMemoriesFeatureStatus implements Packet /* */
```

#### Fields

- `UpdateMemoriesFeatureStatus copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `boolean isFeatureUnlocked`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `UpdateMemoriesFeatureStatus obj`
- `return obj`
- `UpdateMemoriesFeatureStatus other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateMemoriesFeatureStatus clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateMemoriesFeatureStatus deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof UpdateMemoriesFeatureStatus)`
- **ctor** `return(this.isFeatureUnlocked == other.isFeatureUnlocked)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public UpdateMemoriesFeatureStatus()`
- **method** `public UpdateMemoriesFeatureStatus(boolean isFeatureUnlocked)`
- **method** `public UpdateMemoriesFeatureStatus(@Nonnull UpdateMemoriesFeatureStatus other)`
- **method** `new UpdateMemoriesFeatureStatus()`
- **method** `new UpdateMemoriesFeatureStatus()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.isFeatureUnlocked ? 1 : 0)`

