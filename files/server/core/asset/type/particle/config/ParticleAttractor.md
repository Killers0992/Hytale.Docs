# server/core/asset/type/particle/config/ParticleAttractor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/particle/config/ParticleAttractor.java`

## Types

### class `ParticleAttractor`

```java
public class ParticleAttractor implements NetworkSerializable<ParticleAttractor> /* */
```

#### Fields

- `BuilderCodec<ParticleAttractor> CODEC`  
  _final_
- `Vector3f dampingMultiplier`  
  _protected_
- `Vector3f linearAcceleration`  
  _protected_
- `Vector3f linearImpulse`  
  _protected_
- `ParticleAttractor packet`
- `return packet`
- `Vector3f position`  
  _protected_
- `float radialAcceleration`  
  _protected_
- `Vector3f radialAxis`  
  _protected_
- `float radialImpulse`  
  _protected_
- `float radialTangentAcceleration`  
  _protected_
- `float radialTangentImpulse`  
  _protected_
- `float radius`  
  _protected_
- `float trailPositionMultiplier`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Vector3f getDampingMultiplier()`  
  _public_
- **method** `Vector3f getLinearAcceleration()`  
  _public_
- **method** `Vector3f getLinearImpulse()`  
  _public_
- **method** `Vector3f getPosition()`  
  _public_
- **method** `float getRadialAcceleration()`  
  _public_
- **method** `Vector3f getRadialAxis()`  
  _public_
- **method** `float getRadialImpulse()`  
  _public_
- **method** `float getRadialTangentAcceleration()`  
  _public_
- **method** `float getRadialTangentImpulse()`  
  _public_
- **method** `float getRadius()`  
  _public_
- **method** `float getTrailPositionMultiplier()`  
  _public_
- **method** `public ParticleAttractor(Vector3f position, Vector3f radialAxis, float trailPositionMultiplier, float radius, float radialAcceleration, float radialTangentAcceleration, Vector3f linearAcceleration, float radialImpulse, float radialTangentImpulse, Vector3f linearImpulse, Vector3f dampingMultiplier)`
- **method** `protected ParticleAttractor()`
- **method** `new ParticleAttractor()`
- **method** `ParticleAttractor toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

