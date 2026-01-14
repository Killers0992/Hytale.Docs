# server/core/asset/type/model/config/camera/CameraSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/model/config/camera/CameraSettings.java`

## Types

### class `CameraSettings`

```java
public class CameraSettings implements NetworkSerializable<CameraSettings> /* */
```

#### Fields

- `BuilderCodec<CameraSettings> CODEC`  
  _final_
- `CameraSettings packet`
- `return packet`
- `CameraAxis pitch`  
  _protected_
- `Vector3f positionOffset`  
  _protected_
- `return this`
- `CameraAxis yaw`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `protected CameraSettings()`
- **method** `public CameraSettings(Vector3f positionOffset, CameraAxis yaw, CameraAxis pitch)`
- **method** `public CameraSettings(CameraSettings other)`
- **method** `new CameraSettings()`
- **method** `new CameraSettings(this)`
- **method** `CameraSettings clone()`  
  _public_
- **method** `CameraAxis getPitch()`  
  _public_
- **method** `Vector3f getPositionOffset()`  
  _public_
- **method** `CameraAxis getYaw()`  
  _public_
- **ctor** `if(this.positionOffset != null)`
- **method** `CameraSettings scale(float scale)`  
  _public_
- **method** `CameraSettings toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

