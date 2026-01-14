# server/core/asset/type/particle/config/ParticleAnimationFrame.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/particle/config/ParticleAnimationFrame.java`

## Types

### class `ParticleAnimationFrame`

```java
public class ParticleAnimationFrame implements NetworkSerializable<ParticleAnimationFrame> /* */
```

#### Fields

- `BuilderCodec<ParticleAnimationFrame> CODEC`  
  _final_
- `Color color`  
  _protected_
- `Range frameIndex`  
  _protected_
- `float opacity`  
  _protected_
- `ParticleAnimationFrame packet`
- `return packet`
- `RangeVector3f rotation`  
  _protected_
- `RangeVector2f scale`  
  _protected_
- `int UNASSIGNED_OPACITY`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Color getColor()`  
  _public_
- **method** `Range getFrameIndex()`  
  _public_
- **method** `float getOpacity()`  
  _public_
- **method** `RangeVector3f getRotation()`  
  _public_
- **method** `RangeVector2f getScale()`  
  _public_
- **method** `public ParticleAnimationFrame(Range frameIndex, RangeVector2f scale, RangeVector3f rotation, Color color, float opacity)`
- **method** `new ParticleAnimationFrame()`
- **method** `protected ParticleAnimationFrame()`
- **method** `ParticleAnimationFrame toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

