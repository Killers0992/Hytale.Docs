# protocol/packets/world/SetChunkHeightmap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/SetChunkHeightmap.java`

## Types

### class `SetChunkHeightmap`

```java
public class SetChunkHeightmap implements Packet
```

#### Fields

- `int arrLen`
- `SetChunkHeightmap copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `byte[] heightmap`  
  _public_
- `int heightmapCount`
- `< heightmapCount`
- `int heightmapCount`
- `int heightmapVarLen`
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
- `SetChunkHeightmap obj`
- `return obj`
- `SetChunkHeightmap other`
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

- **ctor** `arrayTooLong("Heightmap", heightmapCount, 4096000)`
- **ctor** `arrayTooLong("Heightmap", this.heightmap.length, 4096000)`
- **method** `SetChunkHeightmap clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetChunkHeightmap deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid array count for Heightmap")`
- **ctor** `error("Heightmap exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Heightmap")`
- **ctor** `for(int i = 0; i < heightmapCount; i++)`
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
- **ctor** `hashCode(this.heightmap)`
- **ctor** `if(this.heightmap != null)`
- **ctor** `if(heightmapCount < 0)`
- **ctor** `if(heightmapCount > 4096000)`
- **ctor** `if(obj instanceof SetChunkHeightmap)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Heightmap", heightmapCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetChunkHeightmap()`
- **method** `public SetChunkHeightmap(int x, int z, @Nullable byte[] heightmap)`
- **method** `public SetChunkHeightmap(@Nonnull SetChunkHeightmap other)`
- **method** `new SetChunkHeightmap()`
- **method** `new SetChunkHeightmap()`
- **ctor** `size(heightmapCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.heightmap.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.z)`

