# protocol/packets/auth/ClientReferral.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/auth/ClientReferral.java`

## Types

### class `ClientReferral`

```java
public class ClientReferral implements Packet /* */
```

#### Fields

- `int arrLen`
- `ClientReferral copy`
- `return copy`
- `byte[] data`  
  _public_
- `int dataCount`
- `< dataCount`
- `int dataCount`
- `int dataOffset`
- `int dataOffsetSlot`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `HostAddress hostTo`  
  _public_
- `int hostToOffset`
- `int hostToOffsetSlot`
- `ValidationResult hostToResult`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ClientReferral obj`
- `return obj`
- `ClientReferral other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("Data", dataCount, 4096)`
- **ctor** `arrayTooLong("Data", this.data.length, 4096)`
- **method** `public ClientReferral()`
- **method** `public ClientReferral(@Nullable HostAddress hostTo, @Nullable byte[] data)`
- **method** `public ClientReferral(@Nonnull ClientReferral other)`
- **method** `new ClientReferral()`
- **method** `new ClientReferral()`
- **method** `ClientReferral clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `ClientReferral deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for HostTo")`
- **ctor** `error("Offset out of bounds for HostTo")`
- **ctor** `error("Invalid offset for Data")`
- **ctor** `error("Offset out of bounds for Data")`
- **ctor** `error("Invalid array count for Data")`
- **ctor** `error("Data exceeds max length 4096")`
- **ctor** `error("Buffer overflow reading Data")`
- **ctor** `for(int i = 0; i < dataCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(varPos1 + varIntLen + i * 1)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.hostTo)`
- **ctor** `hashCode(this.data)`
- **ctor** `if(this.hostTo != null)`
- **ctor** `if(this.data != null)`
- **ctor** `if(hostToOffset < 0)`
- **ctor** `if(dataOffset < 0)`
- **ctor** `if(dataCount < 0)`
- **ctor** `if(dataCount > 4096)`
- **ctor** `if(obj instanceof ClientReferral)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Data", dataCount)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(hostToOffsetSlot, -1)`
- **ctor** `setIntLE(dataOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.data.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

