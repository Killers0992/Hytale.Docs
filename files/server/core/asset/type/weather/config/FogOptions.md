# server/core/asset/type/weather/config/FogOptions.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/weather/config/FogOptions.java`

## Types

### class `FogOptions`

```java
public class FogOptions
```

#### Fields

- `BuilderCodec<FogOptions> CODEC`  
  _final_
- `float effectiveViewDistanceMultiplier`  
  _private_
- `Float fogHeightCameraFixed`  
  _private_
- `float fogHeightCameraOffset`  
  _private_
- `boolean ignoreFogLimits`  
  _private_
- `com.hypixel.hytale.protocol.FogOptions proto`
- `return proto`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `floatValue()`
- **ctor** `FogOptions()`
- **method** `float getEffectiveViewDistanceMultiplier()`  
  _public_
- **method** `Float getFogHeightCameraFixed()`  
  _public_
- **method** `float getFogHeightCameraOffset()`  
  _public_
- **ctor** `if(this.fogHeightCameraFixed == null)`
- **method** `boolean isIgnoreFogLimits()`  
  _public_
- **method** `com.hypixel.hytale.protocol.FogOptions toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

