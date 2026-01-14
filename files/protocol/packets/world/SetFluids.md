# protocol/packets/world/SetFluids.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/SetFluids.java`

## Types

### class `SetFluids`

```java
public class SetFluids implements Packet /* */
```

#### Fields

- `int arrLen`
- `SetFluids copy`
- `return copy`
- `byte[] data`  
  _public_
- `int dataCount`
- `< dataCount`
- `int dataCount`
- `int dataVarLen`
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
- `SetFluids obj`
- `return obj`
- `SetFluids other`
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
- `int y`  
  _public_
- `int z`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("Data", dataCount, 4096000)`
- **ctor** `arrayTooLong("Data", this.data.length, 4096000)`
- **method** `SetFluids clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetFluids deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid array count for Data")`
- **ctor** `error("Data exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Data")`
- **ctor** `for(int i = 0; i < dataCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(pos + i * 1)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.x)`
- **ctor** `hashCode(this.y)`
- **ctor** `hashCode(this.z)`
- **ctor** `hashCode(this.data)`
- **ctor** `if(this.data != null)`
- **ctor** `if(dataCount < 0)`
- **ctor** `if(dataCount > 4096000)`
- **ctor** `if(obj instanceof SetFluids)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Data", dataCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetFluids()`
- **method** `public SetFluids(int x, int y, int z, @Nullable byte[] data)`
- **method** `public SetFluids(@Nonnull SetFluids other)`
- **method** `new SetFluids()`
- **method** `new SetFluids()`
- **ctor** `size(dataCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.data.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.y)`
- **ctor** `writeIntLE(this.z)`

