# server/core/asset/type/particle/config/ParticleCollision.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/particle/config/ParticleCollision.java`

## Types

### class `ParticleCollision`

```java
public class ParticleCollision implements NetworkSerializable<ParticleCollision> /* */
```

#### Fields

- `ParticleCollisionAction action`  
  _private_
- `ParticleCollisionBlockType blockType`  
  _private_
- `BuilderCodec<ParticleCollision> CODEC`  
  _final_
- `ParticleCollision packet`
- `return packet`
- `ParticleRotationInfluence particleRotationInfluence`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `ParticleCollisionBlockType getParticleMapCollision()`  
  _public_
- **method** `ParticleRotationInfluence getParticleRotationInfluence()`  
  _public_
- **method** `ParticleCollisionAction getType()`  
  _public_
- **method** `public ParticleCollision(ParticleCollisionBlockType blockType, ParticleCollisionAction action, ParticleRotationInfluence particleRotationInfluence)`
- **method** `new ParticleCollision()`
- **method** `protected ParticleCollision()`
- **method** `ParticleCollision toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

