# server/core/asset/type/particle/config/ParticleSpawner.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/particle/config/ParticleSpawner.java`

## Types

### class `ParticleSpawner`

```java
public class ParticleSpawner implements JsonAssetWithMap<String, DefaultAssetMap<String, ParticleSpawner>>, NetworkSerializable<ParticleSpawner> /* */
```

#### Fields

- `ParticleSpawner>> ASSET_STORE`
- `return ASSET_STORE`
- `ParticleAttractor[] attractors`  
  _protected_
- `ParticleSpawner cached`
- `return cached`
- `SoftReference<ParticleSpawner> cachedPacket`  
  _private_
- `float cameraOffset`  
  _protected_
- `ParticleSpawner> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `RangeVector3f emitOffset`  
  _protected_
- `String id`  
  _protected_
- `InitialVelocity initialVelocity`  
  _protected_
- `IntersectionHighlight intersectionHighlight`  
  _protected_
- `boolean isLowRes`  
  _protected_
- `float lifeSpan`  
  _protected_
- `float lightInfluence`  
  _protected_
- `boolean linearFiltering`  
  _protected_
- `int maxConcurrentParticles`  
  _protected_
- `ParticleSpawner packet`
- `return packet`
- `Particle particle`  
  _protected_
- `String PARTICLE_EXTENSION`  
  _final_
- `String PARTICLE_PATH`  
  _final_
- `ParticleCollision particleCollision`  
  _protected_
- `Rangef particleLifeSpan`  
  _protected_
- `boolean particleRotateWithSpawner`  
  _protected_
- `ParticleRotationInfluence particleRotationInfluence`  
  _protected_
- `FXRenderMode renderMode`  
  _protected_
- `EmitShape shape`  
  _protected_
- `boolean spawnBurst`  
  _protected_
- `Rangef spawnRate`  
  _protected_
- `Range totalParticles`  
  _protected_
- `float trailSpawnerPositionMultiplier`  
  _protected_
- `float trailSpawnerRotationMultiplier`  
  _protected_
- `boolean useEmitDirection`  
  _protected_
- `UVMotion uvMotion`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `float velocityStretchMultiplier`  
  _protected_
- `Rangef waveDelay`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get()`
- **method** `ParticleSpawner> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ParticleSpawner>> getAssetStore()`
- **ctor** `getAssetStore(ParticleSpawner.class)`
- **method** `ParticleAttractor[] getAttractors()`  
  _public_
- **method** `float getCameraOffset()`  
  _public_
- **method** `RangeVector3f getEmitOffset()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `InitialVelocity getInitialVelocity()`  
  _public_
- **method** `IntersectionHighlight getIntersectionHighlight()`  
  _public_
- **method** `float getLifeSpan()`  
  _public_
- **method** `float getLightInfluence()`  
  _public_
- **method** `int getMaxConcurrentParticles()`  
  _public_
- **method** `Particle getParticle()`  
  _public_
- **method** `ParticleCollision getParticleCollision()`  
  _public_
- **method** `Rangef getParticleLifeSpan()`  
  _public_
- **method** `ParticleRotationInfluence getParticleRotationInfluence()`  
  _public_
- **method** `FXRenderMode getRenderMode()`  
  _public_
- **method** `EmitShape getShape()`  
  _public_
- **method** `Rangef getSpawnRate()`  
  _public_
- **method** `Range getTotalParticles()`  
  _public_
- **method** `float getTrailSpawnerPositionMultiplier()`  
  _public_
- **method** `float getTrailSpawnerRotationMultiplier()`  
  _public_
- **method** `boolean getUseEmitDirection()`  
  _public_
- **method** `UVMotion getUVMotion()`  
  _public_
- **method** `float getVelocityStretchMultiplier()`  
  _public_
- **method** `Rangef getWaveDelay()`  
  _public_
- **ctor** `if(this.particle != null)`
- **ctor** `if(this.particleCollision != null)`
- **ctor** `if(this.particleLifeSpan != null)`
- **ctor** `if(this.spawnRate != null)`
- **ctor** `if(this.waveDelay != null)`
- **ctor** `if(this.attractors != null && this.attractors.length > 0)`
- **method** `boolean isLinearFiltering()`  
  _public_
- **method** `boolean isLowRes()`  
  _public_
- **method** `boolean isParticleRotateWithSpawner()`  
  _public_
- **method** `boolean isSpawnBurst()`  
  _public_
- **method** `public ParticleSpawner(String id, Particle particle, FXRenderMode renderMode, EmitShape shape, RangeVector3f emitOffset, boolean useEmitDirection, float cameraOffset, ParticleRotationInfluence particleRotationInfluence, boolean particleRotateWithSpawner, boolean isLowRes, float trailSpawnerPositionMultiplier, float trailSpawnerRotationMultiplier, ParticleCollision particleCollision, float lightInfluence, boolean linearFiltering, Range totalParticles, float lifeSpan, int maxConcurrentParticles, Rangef particleLifeSpan, Rangef spawnRate, boolean spawnBurst, Rangef waveDelay, InitialVelocity initialVelocity, float velocityStretchMultiplier, UVMotion uvMotion, ParticleAttractor[] attractors, IntersectionHighlight intersectionHighlight)`
- **method** `new ParticleSpawner()`
- **method** `protected ParticleSpawner()`
- **method** `ParticleSpawner toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

