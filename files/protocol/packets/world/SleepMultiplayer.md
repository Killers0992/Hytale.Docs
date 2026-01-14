# protocol/packets/world/SleepMultiplayer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/SleepMultiplayer.java`

## Types

### class `SleepMultiplayer`

```java
public class SleepMultiplayer
```

#### Fields

- `int arrLen`
- `int awakeCount`  
  _public_
- `UUID[] awakeSample`  
  _public_
- `int awakeSampleCount`
- `< awakeSampleCount`
- `int awakeSampleCount`
- `int awakeSampleVarLen`
- `SleepMultiplayer copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `SleepMultiplayer obj`
- `return obj`
- `SleepMultiplayer other`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sleepersCount`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("AwakeSample", awakeSampleCount, 4096000)`
- **ctor** `arrayTooLong("AwakeSample", this.awakeSample.length, 4096000)`
- **method** `SleepMultiplayer clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SleepMultiplayer deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid array count for AwakeSample")`
- **ctor** `error("AwakeSample exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading AwakeSample")`
- **ctor** `for(int i = 0; i < awakeSampleCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.sleepersCount)`
- **ctor** `hashCode(this.awakeCount)`
- **ctor** `if(this.awakeSample != null)`
- **ctor** `if(awakeSampleCount < 0)`
- **ctor** `if(awakeSampleCount > 4096000)`
- **ctor** `if(obj instanceof SleepMultiplayer)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("AwakeSample", awakeSampleCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readUUID(buf, pos + i * 16)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(awakeSampleCount)`
- **method** `public SleepMultiplayer()`
- **method** `public SleepMultiplayer(int sleepersCount, int awakeCount, @Nullable UUID[] awakeSample)`
- **method** `public SleepMultiplayer(@Nonnull SleepMultiplayer other)`
- **method** `new SleepMultiplayer()`
- **method** `new SleepMultiplayer()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.awakeSample.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.sleepersCount)`
- **ctor** `writeIntLE(this.awakeCount)`
- **ctor** `writeUUID(buf, item)`

