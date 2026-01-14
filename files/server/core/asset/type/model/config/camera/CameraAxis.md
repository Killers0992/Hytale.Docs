# server/core/asset/type/model/config/camera/CameraAxis.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/model/config/camera/CameraAxis.java`

## Types

### class `CameraAxis`

```java
public class CameraAxis implements NetworkSerializable<CameraAxis> /* */
```

#### Fields

- `Rangef angleRange`  
  _protected_
- `BuilderCodec<CameraAxis> CODEC`  
  _final_
- `CameraAxis packet`
- `return packet`
- `CameraAxis STATIC_HEAD`  
  _final_
- `CameraNode[] targetNodes`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `protected CameraAxis()`
- **method** `public CameraAxis(Rangef angleRange, CameraNode[] targetNodes)`
- **method** `new CameraAxis()`
- **method** `Rangef getAngleRange()`  
  _public_
- **method** `CameraNode[] getTargetNodes()`  
  _public_
- **method** `CameraAxis toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

