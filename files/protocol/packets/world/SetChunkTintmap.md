# protocol/packets/world/SetChunkTintmap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/SetChunkTintmap.java`

## Types

### class `SetChunkTintmap`

```java
public class SetChunkTintmap implements Packet
```

#### Fields

- `int arrLen`
- `SetChunkTintmap copy`
- `return copy`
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
- `SetChunkTintmap obj`
- `return obj`
- `SetChunkTintmap other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `byte[] tintmap`  
  _public_
- `int tintmapCount`
- `< tintmapCount`
- `int tintmapCount`
- `int tintmapVarLen`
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

- **ctor** `arrayTooLong("Tintmap", tintmapCount, 4096000)`
- **ctor** `arrayTooLong("Tintmap", this.tintmap.length, 4096000)`
- **method** `SetChunkTintmap clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetChunkTintmap deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid array count for Tintmap")`
- **ctor** `error("Tintmap exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Tintmap")`
- **ctor** `for(int i = 0; i < tintmapCount; i++)`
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
- **ctor** `hashCode(this.tintmap)`
- **ctor** `if(this.tintmap != null)`
- **ctor** `if(tintmapCount < 0)`
- **ctor** `if(tintmapCount > 4096000)`
- **ctor** `if(obj instanceof SetChunkTintmap)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Tintmap", tintmapCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetChunkTintmap()`
- **method** `public SetChunkTintmap(int x, int z, @Nullable byte[] tintmap)`
- **method** `public SetChunkTintmap(@Nonnull SetChunkTintmap other)`
- **method** `new SetChunkTintmap()`
- **method** `new SetChunkTintmap()`
- **ctor** `size(tintmapCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.tintmap.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.z)`

