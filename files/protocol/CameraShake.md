# protocol/CameraShake.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/CameraShake.java`

## Types

### class `CameraShake`

```java
public class CameraShake
```

#### Fields

- `CameraShake copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `CameraShakeConfig firstPerson`  
  _public_
- `int firstPersonOffset`
- `int firstPersonOffsetSlot`
- `ValidationResult firstPersonResult`
- `int FIXED_BLOCK_SIZE`  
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
- `CameraShake obj`
- `return obj`
- `CameraShake other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int size`
- `return size`
- `int startPos`
- `CameraShakeConfig thirdPerson`  
  _public_
- `int thirdPersonOffset`
- `int thirdPersonOffsetSlot`
- `ValidationResult thirdPersonResult`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `public CameraShake()`
- **method** `public CameraShake(@Nullable CameraShakeConfig firstPerson, @Nullable CameraShakeConfig thirdPerson)`
- **method** `public CameraShake(@Nonnull CameraShake other)`
- **method** `new CameraShake()`
- **method** `new CameraShake()`
- **method** `CameraShake clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `CameraShake deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for FirstPerson")`
- **ctor** `error("Offset out of bounds for FirstPerson")`
- **ctor** `error("Invalid offset for ThirdPerson")`
- **ctor** `error("Offset out of bounds for ThirdPerson")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `hash(new Object[] { this.firstPerson, this.thirdPerson })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.firstPerson != null)`
- **ctor** `if(this.thirdPerson != null)`
- **ctor** `if(firstPersonOffset < 0)`
- **ctor** `if(thirdPersonOffset < 0)`
- **ctor** `if(obj instanceof CameraShake)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(firstPersonOffsetSlot, -1)`
- **ctor** `setIntLE(thirdPersonOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

