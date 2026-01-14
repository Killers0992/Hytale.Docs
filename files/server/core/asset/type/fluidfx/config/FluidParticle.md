# server/core/asset/type/fluidfx/config/FluidParticle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/fluidfx/config/FluidParticle.java`

## Types

### class `FluidParticle`

```java
public class FluidParticle implements NetworkSerializable<FluidParticle> /* */
```

#### Fields

- `FluidParticle cached`
- `return cached`
- `SoftReference<FluidParticle> cachedPacket`  
  _private_
- `BuilderCodec<FluidParticle> CODEC`  
  _final_
- `Color color`  
  _protected_
- `FluidParticle packet`
- `return packet`
- `float scale`  
  _protected_
- `String systemId`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public FluidParticle(String systemId, Color color, float scale)`
- **method** `new FluidParticle()`
- **method** `protected FluidParticle()`
- **ctor** `get()`
- **method** `Color getColor()`  
  _public_
- **method** `float getScale()`  
  _public_
- **method** `String getSystemId()`  
  _public_
- **method** `FluidParticle toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

