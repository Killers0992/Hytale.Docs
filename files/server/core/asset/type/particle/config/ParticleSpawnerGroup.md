# server/core/asset/type/particle/config/ParticleSpawnerGroup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/particle/config/ParticleSpawnerGroup.java`

## Types

### class `ParticleSpawnerGroup`

```java
public class ParticleSpawnerGroup implements NetworkSerializable<ParticleSpawnerGroup> /* */
```

#### Fields

- `ParticleAttractor[] attractors`  
  _protected_
- `BuilderCodec<ParticleSpawnerGroup> CODEC`  
  _final_
- `RangeVector3f emitOffset`  
  _protected_
- `boolean fixedRotation`  
  _protected_
- `InitialVelocity initialVelocity`  
  _protected_
- `Rangef lifeSpan`  
  _protected_
- `int maxConcurrent`  
  _protected_
- `ParticleSpawnerGroup packet`
- `return packet`
- `Vector3f positionOffset`  
  _protected_
- `Direction rotationOffset`  
  _protected_
- `String spawnerId`  
  _protected_
- `Rangef spawnRate`  
  _protected_
- `float startDelay`  
  _protected_
- `int totalSpawners`  
  _protected_
- `Rangef waveDelay`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `ParticleAttractor[] getAttractors()`  
  _public_
- **method** `RangeVector3f getEmitOffset()`  
  _public_
- **method** `InitialVelocity getInitialVelocity()`  
  _public_
- **method** `Rangef getLifeSpan()`  
  _public_
- **method** `int getMaxConcurrent()`  
  _public_
- **method** `Vector3f getPositionOffset()`  
  _public_
- **method** `Direction getRotationOffset()`  
  _public_
- **method** `String getSpawnerId()`  
  _public_
- **method** `Rangef getSpawnRate()`  
  _public_
- **method** `float getStartDelay()`  
  _public_
- **method** `int getTotalSpawners()`  
  _public_
- **method** `Rangef getWaveDelay()`  
  _public_
- **ctor** `if(this.spawnRate != null)`
- **ctor** `if(this.lifeSpan != null)`
- **ctor** `if(this.waveDelay != null)`
- **ctor** `if(this.attractors != null && this.attractors.length > 0)`
- **method** `boolean isFixedRotation()`  
  _public_
- **method** `public ParticleSpawnerGroup(String spawnerId, Vector3f positionOffset, Direction rotationOffset, boolean fixedRotation, Rangef spawnRate, Rangef lifeSpan, float startDelay, Rangef waveDelay, int totalSpawners, int maxConcurrent, InitialVelocity initialVelocity, RangeVector3f emitOffset, ParticleAttractor[] attractors)`
- **method** `new ParticleSpawnerGroup()`
- **method** `protected ParticleSpawnerGroup()`
- **method** `ParticleSpawnerGroup toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

