# server/core/modules/interaction/interaction/config/server/combat/Knockback.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/combat/Knockback.java`

## Types

### class `Knockback`

```java
abstract class Knockback
```

#### Fields

- `BuilderCodec<Knockback> BASE_CODEC`  
  _final_
- `CodecMapCodec<Knockback> CODEC`  
  _final_
- `float duration`  
  _protected_
- `float force`  
  _protected_
- `VelocityConfig velocityConfig`  
  _private_
- `ChangeVelocityType velocityType`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Vector3d calculateVector(Vector3d paramVector3d1, float paramFloat, Vector3d paramVector3d2)`  
  _abstract_
- **method** `new CodecMapCodec("Type", true)`
- **method** `float getDuration()`  
  _public_
- **method** `float getForce()`  
  _public_
- **method** `VelocityConfig getVelocityConfig()`  
  _public_
- **method** `ChangeVelocityType getVelocityType()`  
  _public_
- **method** `String toString()`  
  _public_

