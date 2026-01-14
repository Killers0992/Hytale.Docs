# protocol/packets/camera/SetServerCamera.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/camera/SetServerCamera.java`

## Types

### class `SetServerCamera`

```java
public class SetServerCamera implements Packet /* */
```

#### Fields

- `ServerCameraSettings cameraSettings`  
  _public_
- `ClientCameraView clientCameraView`  
  _public_
- `SetServerCamera copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `boolean isLocked`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `SetServerCamera obj`
- `return obj`
- `SetServerCamera other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetServerCamera clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetServerCamera deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 3)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 157 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.cameraSettings != null)`
- **ctor** `if(obj instanceof SetServerCamera)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `public SetServerCamera(@Nonnull ClientCameraView clientCameraView, boolean isLocked, @Nullable ServerCameraSettings cameraSettings)`
- **method** `public SetServerCamera(@Nonnull SetServerCamera other)`
- **method** `new SetServerCamera()`
- **method** `new SetServerCamera()`
- **method** `public SetServerCamera()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.isLocked ? 1 : 0)`
- **ctor** `writeZero(154)`

