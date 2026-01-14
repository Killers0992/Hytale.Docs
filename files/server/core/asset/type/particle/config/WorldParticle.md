# server/core/asset/type/particle/config/WorldParticle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/particle/config/WorldParticle.java`

## Types

### class `WorldParticle`

```java
public class WorldParticle implements NetworkSerializable<WorldParticle> /* */
```

#### Fields

- `ArrayCodec<WorldParticle> ARRAY_CODEC`  
  _final_
- `BuilderCodec<WorldParticle> CODEC`  
  _final_
- `Color color`  
  _protected_
- `String COLOR_DOC`  
  _final_
- `WorldParticle packet`
- `return packet`
- `String POSITION_OFFSET_DOC`  
  _final_
- `Vector3f positionOffset`  
  _protected_
- `String ROTATION_OFFSET_DOC`  
  _final_
- `Direction rotationOffset`  
  _protected_
- `float scale`  
  _protected_
- `String SCALE_DOC`  
  _final_
- `String SYSTEM_ID_DOC`  
  _final_
- `String systemId`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Color getColor()`  
  _public_
- **method** `Vector3f getPositionOffset()`  
  _public_
- **method** `Direction getRotationOffset()`  
  _public_
- **method** `float getScale()`  
  _public_
- **method** `String getSystemId()`  
  _public_
- **method** `WorldParticle toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `public WorldParticle(String systemId, Color color, float scale, Vector3f positionOffset, Direction rotationOffset)`
- **method** `new WorldParticle()`
- **method** `protected WorldParticle()`

