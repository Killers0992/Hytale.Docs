# protocol/packets/worldmap/MapImage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/worldmap/MapImage.java`

## Types

### class `MapImage`

```java
public class MapImage
```

#### Fields

- `int arrLen`
- `MapImage copy`
- `return copy`
- `int[] data`  
  _public_
- `int dataCount`
- `< dataCount`
- `int dataCount`
- `int dataVarLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int height`  
  _public_
- `int i`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `MapImage obj`
- `return obj`
- `MapImage other`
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
- `int width`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("Data", dataCount, 4096000)`
- **ctor** `arrayTooLong("Data", this.data.length, 4096000)`
- **method** `MapImage clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `MapImage deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid array count for Data")`
- **ctor** `error("Data exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Data")`
- **ctor** `for(int i = 0; i < dataCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(pos + i * 4)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.width)`
- **ctor** `hashCode(this.height)`
- **ctor** `hashCode(this.data)`
- **ctor** `if(this.data != null)`
- **ctor** `if(dataCount < 0)`
- **ctor** `if(dataCount > 4096000)`
- **ctor** `if(obj instanceof MapImage)`
- **ctor** `length(buffer, pos)`
- **method** `public MapImage()`
- **method** `public MapImage(int width, int height, @Nullable int[] data)`
- **method** `public MapImage(@Nonnull MapImage other)`
- **method** `new MapImage()`
- **method** `new MapImage()`
- **ctor** `negativeLength("Data", dataCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(dataCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.data.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.width)`
- **ctor** `writeIntLE(this.height)`
- **ctor** `writeIntLE(item)`

