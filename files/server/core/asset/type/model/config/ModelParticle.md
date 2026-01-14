# server/core/asset/type/model/config/ModelParticle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/model/config/ModelParticle.java`

## Types

### class `ModelParticle`

```java
public class ModelParticle implements NetworkSerializable<ModelParticle> /* */
```

#### Fields

- `ArrayCodec<ModelParticle> ARRAY_CODEC`  
  _final_
- `BuilderCodec<ModelParticle> CODEC`  
  _final_
- `Color color`  
  _protected_
- `boolean detachedFromModel`  
  _protected_
- `ModelParticle packet`
- `return packet`
- `Vector3f positionOffset`  
  _protected_
- `Direction rotationOffset`  
  _protected_
- `float scale`  
  _protected_
- `String systemId`  
  _protected_
- `EntityPart targetEntityPart`  
  _protected_
- `String targetNodeName`  
  _protected_
- `return this`

#### Methods / Constructors

- **ctor** `build()`
- **method** `ModelParticle clone()`  
  _public_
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
- **method** `EntityPart getTargetEntityPart()`  
  _public_
- **method** `String getTargetNodeName()`  
  _public_
- **ctor** `if(this.positionOffset != null)`
- **method** `boolean isDetachedFromModel()`  
  _public_
- **method** `public ModelParticle(String systemId, EntityPart targetEntityPart, String targetNodeName, Color color, float scale, Vector3f positionOffset, Direction rotationOffset, boolean detachedFromModel)`
- **method** `public ModelParticle(ModelParticle other)`
- **method** `new ModelParticle()`
- **method** `new ModelParticle(this)`
- **method** `protected ModelParticle()`
- **method** `ModelParticle scale(float scale)`  
  _public_
- **method** `ModelParticle toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

