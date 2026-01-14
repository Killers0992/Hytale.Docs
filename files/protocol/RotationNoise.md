# protocol/RotationNoise.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/RotationNoise.java`

## Types

### class `RotationNoise`

```java
public class RotationNoise
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `RotationNoise copy`
- `return copy`
- `int elemPos`
- `int elemPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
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
- `RotationNoise obj`
- `return obj`
- `RotationNoise other`
- `NoiseConfig[] pitch`  
  _public_
- `int pitchCount`
- `< pitchCount`
- `int pitchCount`
- `int pitchOffset`
- `int pitchOffsetSlot`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int result`
- `return result`
- `NoiseConfig[] roll`  
  _public_
- `int rollCount`
- `< rollCount`
- `int rollCount`
- `int rollOffset`
- `int rollOffsetSlot`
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
- `NoiseConfig[] yaw`  
  _public_
- `int yawCount`
- `< yawCount`
- `int yawCount`
- `int yawOffset`
- `int yawOffsetSlot`

#### Methods / Constructors

- **ctor** `arrayTooLong("Pitch", pitchCount, 4096000)`
- **ctor** `arrayTooLong("Yaw", yawCount, 4096000)`
- **ctor** `arrayTooLong("Roll", rollCount, 4096000)`
- **ctor** `arrayTooLong("Pitch", this.pitch.length, 4096000)`
- **ctor** `arrayTooLong("Yaw", this.yaw.length, 4096000)`
- **ctor** `arrayTooLong("Roll", this.roll.length, 4096000)`
- **method** `RotationNoise clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **method** `int computeSize()`  
  _public_
- **method** `RotationNoise deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for Pitch")`
- **ctor** `error("Offset out of bounds for Pitch")`
- **ctor** `error("Invalid array count for Pitch")`
- **ctor** `error("Pitch exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Pitch")`
- **ctor** `error("Invalid offset for Yaw")`
- **ctor** `error("Offset out of bounds for Yaw")`
- **ctor** `error("Invalid array count for Yaw")`
- **ctor** `error("Yaw exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Yaw")`
- **ctor** `error("Invalid offset for Roll")`
- **ctor** `error("Offset out of bounds for Roll")`
- **ctor** `error("Invalid array count for Roll")`
- **ctor** `error("Roll exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Roll")`
- **ctor** `for(int i = 0; i < pitchCount; i++)`
- **ctor** `for(int i = 0; i < yawCount; i++)`
- **ctor** `for(int i = 0; i < rollCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.pitch != null)`
- **ctor** `if(this.yaw != null)`
- **ctor** `if(this.roll != null)`
- **ctor** `if(pitchOffset < 0)`
- **ctor** `if(pitchCount < 0)`
- **ctor** `if(pitchCount > 4096000)`
- **ctor** `if(yawOffset < 0)`
- **ctor** `if(yawCount < 0)`
- **ctor** `if(yawCount > 4096000)`
- **ctor** `if(rollOffset < 0)`
- **ctor** `if(rollCount < 0)`
- **ctor** `if(rollCount > 4096000)`
- **ctor** `if(obj instanceof RotationNoise)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buf, pos2)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Pitch", pitchCount)`
- **ctor** `negativeLength("Yaw", yawCount)`
- **ctor** `negativeLength("Roll", rollCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `public RotationNoise()`
- **method** `public RotationNoise(@Nullable NoiseConfig[] pitch, @Nullable NoiseConfig[] yaw, @Nullable NoiseConfig[] roll)`
- **method** `public RotationNoise(@Nonnull RotationNoise other)`
- **method** `new RotationNoise()`
- **method** `new RotationNoise()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(pitchOffsetSlot, -1)`
- **ctor** `setIntLE(yawOffsetSlot, -1)`
- **ctor** `setIntLE(rollOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.pitch.length)`
- **ctor** `write(buf, this.yaw.length)`
- **ctor** `write(buf, this.roll.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

