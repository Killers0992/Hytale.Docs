# protocol/packets/world/SetChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/SetChunk.java`

## Types

### class `SetChunk`

```java
public class SetChunk implements Packet /* */
```

#### Fields

- `int arrLen`
- `int arrLen`
- `int arrLen`
- `SetChunk copy`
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
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `byte[] globalLight`  
  _public_
- `int globalLightCount`
- `< globalLightCount`
- `int globalLightCount`
- `int globalLightOffset`
- `int globalLightOffsetSlot`
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `byte[] localLight`  
  _public_
- `int localLightCount`
- `< localLightCount`
- `int localLightCount`
- `int localLightOffset`
- `int localLightOffsetSlot`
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
- `SetChunk obj`
- `return obj`
- `SetChunk other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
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
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int x`  
  _public_
- `int y`  
  _public_
- `int z`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("LocalLight", localLightCount, 4096000)`
- **ctor** `arrayTooLong("GlobalLight", globalLightCount, 4096000)`
- **ctor** `arrayTooLong("Data", dataCount, 4096000)`
- **ctor** `arrayTooLong("LocalLight", this.localLight.length, 4096000)`
- **ctor** `arrayTooLong("GlobalLight", this.globalLight.length, 4096000)`
- **ctor** `arrayTooLong("Data", this.data.length, 4096000)`
- **method** `SetChunk clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetChunk deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 25 bytes")`
- **ctor** `error("Invalid offset for LocalLight")`
- **ctor** `error("Offset out of bounds for LocalLight")`
- **ctor** `error("Invalid array count for LocalLight")`
- **ctor** `error("LocalLight exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading LocalLight")`
- **ctor** `error("Invalid offset for GlobalLight")`
- **ctor** `error("Offset out of bounds for GlobalLight")`
- **ctor** `error("Invalid array count for GlobalLight")`
- **ctor** `error("GlobalLight exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading GlobalLight")`
- **ctor** `error("Invalid offset for Data")`
- **ctor** `error("Offset out of bounds for Data")`
- **ctor** `error("Invalid array count for Data")`
- **ctor** `error("Data exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Data")`
- **ctor** `for(int i = 0; i < localLightCount; i++)`
- **ctor** `for(int i = 0; i < globalLightCount; i++)`
- **ctor** `for(int i = 0; i < dataCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(varPos0 + varIntLen + i * 1)`
- **ctor** `getByte(varPos1 + varIntLen + i * 1)`
- **ctor** `getByte(varPos2 + varIntLen + i * 1)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.x)`
- **ctor** `hashCode(this.y)`
- **ctor** `hashCode(this.z)`
- **ctor** `hashCode(this.localLight)`
- **ctor** `hashCode(this.globalLight)`
- **ctor** `hashCode(this.data)`
- **ctor** `if(this.localLight != null)`
- **ctor** `if(this.globalLight != null)`
- **ctor** `if(this.data != null)`
- **ctor** `if(localLightOffset < 0)`
- **ctor** `if(localLightCount < 0)`
- **ctor** `if(localLightCount > 4096000)`
- **ctor** `if(globalLightOffset < 0)`
- **ctor** `if(globalLightCount < 0)`
- **ctor** `if(globalLightCount > 4096000)`
- **ctor** `if(dataOffset < 0)`
- **ctor** `if(dataCount < 0)`
- **ctor** `if(dataCount > 4096000)`
- **ctor** `if(obj instanceof SetChunk)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("LocalLight", localLightCount)`
- **ctor** `negativeLength("GlobalLight", globalLightCount)`
- **ctor** `negativeLength("Data", dataCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetChunk(int x, int y, int z, @Nullable byte[] localLight, @Nullable byte[] globalLight, @Nullable byte[] data)`
- **method** `public SetChunk()`
- **method** `public SetChunk(@Nonnull SetChunk other)`
- **method** `new SetChunk()`
- **method** `new SetChunk()`
- **ctor** `setIntLE(localLightOffsetSlot, -1)`
- **ctor** `setIntLE(globalLightOffsetSlot, -1)`
- **ctor** `setIntLE(dataOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.localLight.length)`
- **ctor** `write(buf, this.globalLight.length)`
- **ctor** `write(buf, this.data.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`
- **ctor** `writeByte(item)`
- **ctor** `writeByte(item)`
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.y)`
- **ctor** `writeIntLE(this.z)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

