# protocol/packets/world/UnloadChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/UnloadChunk.java`

## Types

### class `UnloadChunk`

```java
public class UnloadChunk implements Packet /* */
```

#### Fields

- `int chunkX`  
  _public_
- `int chunkZ`  
  _public_
- `UnloadChunk copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `UnloadChunk obj`
- `return obj`
- `UnloadChunk other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UnloadChunk clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UnloadChunk deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof UnloadChunk)`
- **ctor** `return(this.chunkX == other.chunkX && this.chunkZ == other.chunkZ)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public UnloadChunk()`
- **method** `public UnloadChunk(int chunkX, int chunkZ)`
- **method** `public UnloadChunk(@Nonnull UnloadChunk other)`
- **method** `new UnloadChunk()`
- **method** `new UnloadChunk()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.chunkX)`
- **ctor** `writeIntLE(this.chunkZ)`

