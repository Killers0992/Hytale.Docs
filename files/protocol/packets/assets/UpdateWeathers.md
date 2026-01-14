# protocol/packets/assets/UpdateWeathers.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateWeathers.java`

## Types

### class `UpdateWeathers`

```java
public class UpdateWeathers implements Packet
```

#### Fields

- `UpdateWeathers copy`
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
- `Weather> m`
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
- `UpdateWeathers obj`
- `return obj`
- `UpdateWeathers other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `UpdateType type`  
  _public_
- `Weather val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `Weather> weathers`
- `int weathersCount`
- `< weathersCount`
- `int weathersCount`
- `< weathersCount`
- `int weathersSize`

#### Methods / Constructors

- **method** `UpdateWeathers clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateWeathers deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("Weathers", weathersCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid dictionary count for Weathers")`
- **ctor** `error("Weathers exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < weathersCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < weathersCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.weathers != null)`
- **ctor** `if(this.weathers != null)`
- **ctor** `if(weathersCount < 0)`
- **ctor** `if(weathersCount > 4096000)`
- **ctor** `if(this.weathers != null)`
- **ctor** `if(obj instanceof UpdateWeathers)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Weathers", weathersCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(weathersCount)`
- **method** `public UpdateWeathers(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, Weather> weathers)`
- **method** `public UpdateWeathers(@Nonnull UpdateWeathers other)`
- **method** `new UpdateWeathers()`
- **method** `new UpdateWeathers()`
- **method** `public UpdateWeathers()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.maxId)`

