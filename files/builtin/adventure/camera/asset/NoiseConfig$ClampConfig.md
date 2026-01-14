# builtin/adventure/camera/asset/NoiseConfig$ClampConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/camera/asset/NoiseConfig$ClampConfig.java`

## Types

### class `ClampConfig`

```java
public class ClampConfig implements NetworkSerializable<ClampConfig> /* */
```

#### Fields

- `BuilderCodec<ClampConfig> CODEC`  
  _final_
- `float max`  
  _protected_
- `float min`  
  _protected_
- `ClampConfig NONE`  
  _final_
- `boolean normalize`  
  _protected_

#### Methods / Constructors

- **ctor** `afterDecode(range -> { range.min = Math.min(range.min, range.max)`
- **ctor** `build()`
- **method** `new ClampConfig()`
- **method** `new ClampConfig(this.min, this.max, this.normalize)`
- **ctor** `max(range.min, range.max)`
- **method** `ClampConfig toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

