# protocol/InteractionCameraSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/InteractionCameraSettings.java`

## Types

### class `InteractionCameraSettings`

```java
public class InteractionCameraSettings
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `InteractionCameraSettings copy`
- `return copy`
- `int elemPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `InteractionCamera[] firstPerson`  
  _public_
- `int firstPersonCount`
- `< firstPersonCount`
- `int firstPersonCount`
- `int firstPersonOffset`
- `int firstPersonOffsetSlot`
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `InteractionCameraSettings obj`
- `return obj`
- `InteractionCameraSettings other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `int startPos`
- `InteractionCamera[] thirdPerson`  
  _public_
- `int thirdPersonCount`
- `< thirdPersonCount`
- `int thirdPersonCount`
- `int thirdPersonOffset`
- `int thirdPersonOffsetSlot`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("FirstPerson", firstPersonCount, 4096000)`
- **ctor** `arrayTooLong("ThirdPerson", thirdPersonCount, 4096000)`
- **ctor** `arrayTooLong("FirstPerson", this.firstPerson.length, 4096000)`
- **ctor** `arrayTooLong("ThirdPerson", this.thirdPerson.length, 4096000)`
- **method** `InteractionCameraSettings clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **method** `int computeSize()`  
  _public_
- **method** `InteractionCameraSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for FirstPerson")`
- **ctor** `error("Offset out of bounds for FirstPerson")`
- **ctor** `error("Invalid array count for FirstPerson")`
- **ctor** `error("FirstPerson exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading FirstPerson")`
- **ctor** `error("Invalid offset for ThirdPerson")`
- **ctor** `error("Offset out of bounds for ThirdPerson")`
- **ctor** `error("Invalid array count for ThirdPerson")`
- **ctor** `error("ThirdPerson exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ThirdPerson")`
- **ctor** `for(int i = 0; i < firstPersonCount; i++)`
- **ctor** `for(int i = 0; i < thirdPersonCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.firstPerson != null)`
- **ctor** `if(this.thirdPerson != null)`
- **ctor** `if(firstPersonOffset < 0)`
- **ctor** `if(firstPersonCount < 0)`
- **ctor** `if(firstPersonCount > 4096000)`
- **ctor** `if(thirdPersonOffset < 0)`
- **ctor** `if(thirdPersonCount < 0)`
- **ctor** `if(thirdPersonCount > 4096000)`
- **ctor** `if(obj instanceof InteractionCameraSettings)`
- **method** `public InteractionCameraSettings()`
- **method** `public InteractionCameraSettings(@Nullable InteractionCamera[] firstPerson, @Nullable InteractionCamera[] thirdPerson)`
- **method** `public InteractionCameraSettings(@Nonnull InteractionCameraSettings other)`
- **method** `new InteractionCameraSettings()`
- **method** `new InteractionCameraSettings()`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("FirstPerson", firstPersonCount)`
- **ctor** `negativeLength("ThirdPerson", thirdPersonCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(firstPersonOffsetSlot, -1)`
- **ctor** `setIntLE(thirdPersonOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.firstPerson.length)`
- **ctor** `write(buf, this.thirdPerson.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

