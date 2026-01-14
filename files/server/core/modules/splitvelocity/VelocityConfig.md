# server/core/modules/splitvelocity/VelocityConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/splitvelocity/VelocityConfig.java`

## Types

### class `VelocityConfig`

```java
public class VelocityConfig implements NetworkSerializable<VelocityConfig> /* */
```

#### Fields

- `float airResistance`  
  _private_
- `float airResistanceMax`  
  _private_
- `BuilderCodec<VelocityConfig> CODEC`  
  _static_
- `float groundResistance`  
  _private_
- `float groundResistanceMax`  
  _private_
- `VelocityThresholdStyle style`  
  _private_
- `float threshold`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `float getAirResistance()`  
  _public_
- **method** `float getAirResistanceMax()`  
  _public_
- **method** `float getGroundResistance()`  
  _public_
- **method** `float getGroundResistanceMax()`  
  _public_
- **method** `VelocityThresholdStyle getStyle()`  
  _public_
- **method** `float getThreshold()`  
  _public_
- **method** `VelocityConfig toPacket()`  
  _public_
- **method** `new VelocityConfig(this.groundResistance, this.groundResistanceMax, this.airResistance, this.airResistanceMax, this.threshold, this.style)`

