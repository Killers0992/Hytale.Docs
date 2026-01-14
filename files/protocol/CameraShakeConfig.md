# protocol/CameraShakeConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/CameraShakeConfig.java`

## Types

### class `CameraShakeConfig`

```java
public class CameraShakeConfig
```

#### Fields

- `boolean continuous`  
  _public_
- `CameraShakeConfig copy`
- `return copy`
- `float duration`  
  _public_
- `EasingConfig easeIn`  
  _public_
- `EasingConfig easeOut`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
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
- `CameraShakeConfig obj`
- `return obj`
- `OffsetNoise offset`  
  _public_
- `int offsetOffset`
- `int offsetOffsetSlot`
- `ValidationResult offsetResult`
- `CameraShakeConfig other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `RotationNoise rotation`  
  _public_
- `int rotationOffset`
- `int rotationOffsetSlot`
- `ValidationResult rotationResult`
- `int size`
- `return size`
- `int startPos`
- `float startTime`  
  _public_
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `public CameraShakeConfig()`
- **method** `public CameraShakeConfig(float duration, float startTime, boolean continuous, @Nullable EasingConfig easeIn, @Nullable EasingConfig easeOut, @Nullable OffsetNoise offset, @Nullable RotationNoise rotation)`
- **method** `public CameraShakeConfig(@Nonnull CameraShakeConfig other)`
- **method** `new CameraShakeConfig()`
- **method** `new CameraShakeConfig()`
- **method** `CameraShakeConfig clone()`  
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
- **method** `CameraShakeConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 10)`
- **ctor** `deserialize(buf, offset + 15)`
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 28 bytes")`
- **ctor** `error("Invalid offset for Offset")`
- **ctor** `error("Offset out of bounds for Offset")`
- **ctor** `error("Invalid offset for Rotation")`
- **ctor** `error("Offset out of bounds for Rotation")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getIntLE(offset + 20)`
- **ctor** `getIntLE(offset + 24)`
- **ctor** `getIntLE(offset + 20)`
- **ctor** `getIntLE(offset + 24)`
- **ctor** `getIntLE(offset + 20)`
- **ctor** `getIntLE(offset + 24)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.easeIn != null)`
- **ctor** `if(this.easeOut != null)`
- **ctor** `if(this.offset != null)`
- **ctor** `if(this.rotation != null)`
- **ctor** `if(offsetOffset < 0)`
- **ctor** `if(rotationOffset < 0)`
- **ctor** `if(obj instanceof CameraShakeConfig)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(offsetOffsetSlot, -1)`
- **ctor** `setIntLE(rotationOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.continuous ? 1 : 0)`
- **ctor** `writeFloatLE(this.duration)`
- **ctor** `writeFloatLE(this.startTime)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeZero(5)`
- **ctor** `writeZero(5)`

