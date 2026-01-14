# server/core/modules/interaction/interaction/config/InteractionEffects.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/InteractionEffects.java`

## Types

### class `InteractionEffects`

```java
public class InteractionEffects implements NetworkSerializable<InteractionEffects> /* */
```

#### Fields

- `String cameraEffectId`  
  _protected_
- `int cameraEffectIndex`  
  _protected_
- `CameraEffect cameraShakeEffect`
- `boolean clearAnimationOnFinish`  
  _protected_
- `boolean clearSoundEventOnFinish`  
  _protected_
- `BuilderCodec<InteractionEffects> CODEC`  
  _final_
- `ModelParticle[] firstPersonParticles`  
  _protected_
- `int i`
- `int i`
- `String itemAnimationId`  
  _protected_
- `String itemPlayerAnimationsId`  
  _protected_
- `String localSoundEventId`  
  _protected_
- `int localSoundEventIndex`  
  _transient_
- `MovementEffects movementEffects`  
  _protected_
- `String onFinishLocalSoundEventId`  
  _protected_
- `int onFinishLocalSoundEventIndex`  
  _transient_
- `InteractionEffects packet`
- `return packet`
- `ModelParticle[] particles`  
  _protected_
- `float startDelay`  
  _protected_
- `ModelTrail[] trails`  
  _protected_
- `boolean waitForAnimationToFinish`  
  _protected_
- `String worldSoundEventId`  
  _protected_
- `int worldSoundEventIndex`  
  _transient_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `createCameraShakePacket()`
- **ctor** `for(int i = 0; i < this.particles.length; i++)`
- **ctor** `for(int i = 0; i < this.firstPersonParticles.length; i++)`
- **ctor** `getAsset(this.cameraEffectIndex)`
- **ctor** `getIndex(this.worldSoundEventId)`
- **ctor** `getIndex(this.localSoundEventId)`
- **ctor** `getIndex(this.cameraEffectId)`
- **method** `String getItemAnimationId()`  
  _public_
- **method** `String getItemPlayerAnimationsId()`  
  _public_
- **method** `String getLocalSoundEventId()`  
  _public_
- **method** `int getLocalSoundEventIndex()`  
  _public_
- **method** `MovementEffects getMovementEffects()`  
  _public_
- **method** `ModelParticle[] getParticles()`  
  _public_
- **method** `float getStartDelay()`  
  _public_
- **method** `ModelTrail[] getTrails()`  
  _public_
- **method** `String getWorldSoundEventId()`  
  _public_
- **method** `int getWorldSoundEventIndex()`  
  _public_
- **ctor** `if(this.particles != null && this.particles.length > 0)`
- **ctor** `if(this.firstPersonParticles != null && this.firstPersonParticles.length > 0)`
- **ctor** `if(this.cameraEffectIndex != Integer.MIN_VALUE)`
- **ctor** `if(cameraShakeEffect != null)`
- **ctor** `if(this.movementEffects != null)`
- **ctor** `if(this.worldSoundEventId != null)`
- **ctor** `if(this.localSoundEventId != null)`
- **ctor** `if(this.cameraEffectId != null)`
- **method** `new InteractionEffects()`
- **method** `boolean isClearAnimationOnFinish()`  
  _public_
- **method** `boolean isWaitForAnimationToFinish()`  
  _public_
- **method** `void processConfig()`  
  _protected_
- **method** `InteractionEffects toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

