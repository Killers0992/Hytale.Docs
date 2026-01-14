# protocol/packets/world/UpdateEnvironmentMusic.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/UpdateEnvironmentMusic.java`

## Types

### class `UpdateEnvironmentMusic`

```java
public class UpdateEnvironmentMusic implements Packet /* */
```

#### Fields

- `UpdateEnvironmentMusic copy`
- `return copy`
- `int environmentIndex`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `UpdateEnvironmentMusic obj`
- `return obj`
- `UpdateEnvironmentMusic other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateEnvironmentMusic clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateEnvironmentMusic deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof UpdateEnvironmentMusic)`
- **ctor** `return(this.environmentIndex == other.environmentIndex)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public UpdateEnvironmentMusic()`
- **method** `public UpdateEnvironmentMusic(int environmentIndex)`
- **method** `public UpdateEnvironmentMusic(@Nonnull UpdateEnvironmentMusic other)`
- **method** `new UpdateEnvironmentMusic()`
- **method** `new UpdateEnvironmentMusic()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.environmentIndex)`

