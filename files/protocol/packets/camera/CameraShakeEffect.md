# protocol/packets/camera/CameraShakeEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/camera/CameraShakeEffect.java`

## Types

### class `CameraShakeEffect`

```java
public class CameraShakeEffect implements Packet /* */
```

#### Fields

- `int cameraShakeId`  
  _public_
- `CameraShakeEffect copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float intensity`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `AccumulationMode mode`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `CameraShakeEffect obj`
- `return obj`
- `CameraShakeEffect other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public CameraShakeEffect(int cameraShakeId, float intensity, @Nonnull AccumulationMode mode)`
- **method** `public CameraShakeEffect(@Nonnull CameraShakeEffect other)`
- **method** `new CameraShakeEffect()`
- **method** `new CameraShakeEffect()`
- **method** `public CameraShakeEffect()`
- **method** `CameraShakeEffect clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `CameraShakeEffect deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `getFloatLE(offset + 4)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof CameraShakeEffect)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.intensity)`
- **ctor** `writeIntLE(this.cameraShakeId)`

