# server/core/asset/type/particle/config/Particle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/particle/config/Particle.java`

## Types

### class `Particle`

```java
public class Particle implements NetworkSerializable<Particle> /* */
```

#### Fields

- `Int2ObjectMap<ParticleAnimationFrame> animation`  
  _protected_
- `BuilderCodec<Particle> CODEC`  
  _final_
- `ParticleAnimationFrame collisionAnimationFrame`  
  _protected_
- `Int2ObjectMap.Entry<ParticleAnimationFrame> entry`
- `Size frameSize`  
  _protected_
- `ParticleAnimationFrame initialAnimationFrame`  
  _protected_
- `ObjectIterator<Int2ObjectMap.Entry<ParticleAnimationFrame>> objectIterator`
- `Particle packet`
- `return packet`
- `ParticleScaleRatioConstraint scaleRatioConstraint`  
  _protected_
- `SoftParticle softParticle`  
  _protected_
- `float softParticlesFadeFactor`  
  _protected_
- `String texture`  
  _protected_
- `boolean useSpriteBlending`  
  _protected_
- `ParticleUVOption uvOption`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Int2ObjectMap<ParticleAnimationFrame> getAnimation()`  
  _public_
- **method** `ParticleAnimationFrame getCollisionAnimationFrame()`  
  _public_
- **method** `Size getFrameSize()`  
  _public_
- **method** `ParticleAnimationFrame getInitialAnimationFrame()`  
  _public_
- **method** `ParticleScaleRatioConstraint getScaleRatioConstraint()`  
  _public_
- **method** `SoftParticle getSoftParticle()`  
  _public_
- **method** `float getSoftParticlesFadeFactor()`  
  _public_
- **method** `String getTexture()`  
  _public_
- **method** `ParticleUVOption getUvOption()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(this.initialAnimationFrame != null)`
- **ctor** `if(this.collisionAnimationFrame != null)`
- **ctor** `if(this.animation != null)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `boolean isUseSpriteBlending()`  
  _public_
- **ctor** `iterator()`
- **ctor** `next()`
- **method** `public Particle(String texture, Size frameSize, ParticleUVOption uvOption, ParticleScaleRatioConstraint scaleRatioConstraint, SoftParticle softParticle, float softParticlesFadeFactor, boolean useSpriteBlending, ParticleAnimationFrame initialAnimationFrame, ParticleAnimationFrame collisionAnimationFrame, Int2ObjectMap<ParticleAnimationFrame> animation)`
- **method** `new Particle()`
- **method** `protected Particle()`
- **method** `Particle toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

