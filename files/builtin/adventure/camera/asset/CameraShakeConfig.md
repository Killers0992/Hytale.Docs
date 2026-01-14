# builtin/adventure/camera/asset/CameraShakeConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/camera/asset/CameraShakeConfig.java`

## Types

### class `CameraShakeConfig`

```java
public class CameraShakeConfig implements NetworkSerializable<CameraShakeConfig> /* */
```

#### Fields

- `BuilderCodec<CameraShakeConfig> CODEC`  
  _final_
- `BuilderCodec<OffsetNoise> CODEC`  
  _final_
- `BuilderCodec<RotationNoise> CODEC`  
  _final_
- `boolean continuous`
- `float duration`  
  _protected_
- `EasingConfig easeIn`  
  _protected_
- `EasingConfig easeOut`  
  _protected_
- `OffsetNoise NONE`  
  _final_
- `RotationNoise NONE`  
  _final_
- `OffsetNoise offset`  
  _protected_
- `NoiseConfig[] pitch`  
  _protected_
- `NoiseConfig[] roll`  
  _protected_
- `RotationNoise rotation`  
  _protected_
- `Float startTime`  
  _protected_
- `float startTime`
- `NoiseConfig[] x`  
  _protected_
- `NoiseConfig[] y`  
  _protected_
- `NoiseConfig[] yaw`  
  _protected_
- `NoiseConfig[] z`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `floatValue()`
- **method** `new OffsetNoise()`
- **method** `new RotationNoise()`
- **method** `CameraShakeConfig toPacket()`  
  _public_
- **method** `com.hypixel.hytale.protocol.OffsetNoise toPacket()`  
  _public_
- **method** `com.hypixel.hytale.protocol.RotationNoise toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `OffsetNoise`

```java
static class OffsetNoise implements NetworkSerializable<com.hypixel.hytale.protocol.OffsetNoise> /* */
```

#### Fields

- `BuilderCodec<OffsetNoise> CODEC`  
  _final_
- `OffsetNoise NONE`  
  _final_
- `NoiseConfig[] x`  
  _protected_
- `NoiseConfig[] y`  
  _protected_
- `NoiseConfig[] z`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new OffsetNoise()`
- **method** `com.hypixel.hytale.protocol.OffsetNoise toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

### class `RotationNoise`

```java
static class RotationNoise implements NetworkSerializable<com.hypixel.hytale.protocol.RotationNoise> /* */
```

#### Fields

- `BuilderCodec<RotationNoise> CODEC`  
  _final_
- `RotationNoise NONE`  
  _final_
- `NoiseConfig[] pitch`  
  _protected_
- `NoiseConfig[] roll`  
  _protected_
- `NoiseConfig[] yaw`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new RotationNoise()`
- **method** `com.hypixel.hytale.protocol.RotationNoise toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

