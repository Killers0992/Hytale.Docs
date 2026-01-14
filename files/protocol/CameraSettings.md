# protocol/CameraSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/CameraSettings.java`

## Types

### class `CameraSettings`

```java
public class CameraSettings
```

#### Fields

- `CameraSettings copy`
- `return copy`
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
- `CameraSettings obj`
- `return obj`
- `CameraSettings other`
- `CameraAxis pitch`  
  _public_
- `int pitchOffset`
- `int pitchOffsetSlot`
- `ValidationResult pitchResult`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `Vector3f positionOffset`  
  _public_
- `int size`
- `return size`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`
- `CameraAxis yaw`  
  _public_
- `int yawOffset`
- `int yawOffsetSlot`
- `ValidationResult yawResult`

#### Methods / Constructors

- **method** `public CameraSettings()`
- **method** `public CameraSettings(@Nullable Vector3f positionOffset, @Nullable CameraAxis yaw, @Nullable CameraAxis pitch)`
- **method** `public CameraSettings(@Nonnull CameraSettings other)`
- **method** `new CameraSettings()`
- **method** `new CameraSettings()`
- **method** `CameraSettings clone()`  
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
- **method** `CameraSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 21 bytes")`
- **ctor** `error("Invalid offset for Yaw")`
- **ctor** `error("Offset out of bounds for Yaw")`
- **ctor** `error("Invalid offset for Pitch")`
- **ctor** `error("Offset out of bounds for Pitch")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `hash(new Object[] { this.positionOffset, this.yaw, this.pitch })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.positionOffset != null)`
- **ctor** `if(this.yaw != null)`
- **ctor** `if(this.pitch != null)`
- **ctor** `if(yawOffset < 0)`
- **ctor** `if(pitchOffset < 0)`
- **ctor** `if(obj instanceof CameraSettings)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(yawOffsetSlot, -1)`
- **ctor** `setIntLE(pitchOffsetSlot, -1)`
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
- **ctor** `writeZero(12)`

