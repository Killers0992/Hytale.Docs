# builtin/adventure/camera/asset/cameraeffect/CameraShakeEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/camera/asset/cameraeffect/CameraShakeEffect.java`

## Types

### class `CameraShakeEffect`

```java
public class CameraShakeEffect extends CameraEffect /* */
```

#### Fields

- `AccumulationMode accumulationMode`
- `String cameraShakeId`  
  _protected_
- `int cameraShakeIndex`  
  _protected_
- `BuilderCodec<CameraShakeEffect> CODEC`  
  _final_
- `ShakeIntensity intensity`  
  _protected_
- `float intensity`
- `float intensity`
- `return intensityContext`
- `return intensityContext`
- `ShakeIntensity.Modifier modifier`

#### Methods / Constructors

- **ctor** `apply(intensityContext)`
- **ctor** `build()`
- **method** `float calculateIntensity(float intensityContext)`  
  _public_
- **ctor** `calculateIntensity(intensityContext)`
- **ctor** `CameraShakeEffect(this.cameraShakeIndex, intensity, accumulationMode)`
- **method** `com.hypixel.hytale.protocol.packets.camera.CameraShakeEffect createCameraShakePacket()`  
  _public_
- **method** `return createCameraShakePacket(intensity)`
- **method** `com.hypixel.hytale.protocol.packets.camera.CameraShakeEffect createCameraShakePacket(float intensityContext)`  
  _public_
- **method** `AccumulationMode getAccumulationMode()`  
  _public_
- **ctor** `getAccumulationMode()`
- **ctor** `getAccumulationMode()`
- **method** `float getDefaultIntensityContext()`  
  _public_
- **ctor** `getDefaultIntensityContext()`
- **ctor** `getIndex(cameraShakeEffect.cameraShakeId)`
- **ctor** `getModifier()`
- **ctor** `getValue()`
- **method** `String toString()`  
  _public_

