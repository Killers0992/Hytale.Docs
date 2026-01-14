# protocol/packets/camera/SetFlyCameraMode.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/camera/SetFlyCameraMode.java`

## Types

### class `SetFlyCameraMode`

```java
public class SetFlyCameraMode implements Packet /* */
```

#### Fields

- `SetFlyCameraMode copy`
- `return copy`
- `boolean entering`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SetFlyCameraMode obj`
- `return obj`
- `SetFlyCameraMode other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetFlyCameraMode clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetFlyCameraMode deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SetFlyCameraMode)`
- **ctor** `return(this.entering == other.entering)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetFlyCameraMode()`
- **method** `public SetFlyCameraMode(boolean entering)`
- **method** `public SetFlyCameraMode(@Nonnull SetFlyCameraMode other)`
- **method** `new SetFlyCameraMode()`
- **method** `new SetFlyCameraMode()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.entering ? 1 : 0)`

