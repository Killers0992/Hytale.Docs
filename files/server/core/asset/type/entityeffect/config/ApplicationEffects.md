# server/core/asset/type/entityeffect/config/ApplicationEffects.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/entityeffect/config/ApplicationEffects.java`

## Types

### class `ApplicationEffects`

```java
public class ApplicationEffects implements NetworkSerializable<ApplicationEffects> /* */
```

#### Fields

- `AbilityEffects abilityEffects`  
  _protected_
- `BuilderCodec<ApplicationEffects> CODEC`  
  _final_
- `String entityAnimationId`  
  _protected_
- `Color entityBottomTint`  
  _protected_
- `Color entityTopTint`  
  _protected_
- `ModelParticle[] firstPersonParticles`  
  _protected_
- `float horizontalSpeedMultiplier`  
  _protected_
- `int i`
- `int i`
- `float knockbackMultiplier`  
  _protected_
- `String modelVFXId`  
  _protected_
- `float mouseSensitivityAdjustmentDuration`  
  _private_
- `float mouseSensitivityAdjustmentTarget`  
  _private_
- `MovementEffects movementEffects`  
  _protected_
- `ApplicationEffects packet`
- `return packet`
- `ModelParticle[] particles`  
  _protected_
- `String screenEffect`  
  _protected_
- `SoundEvent> soundEventAssetMap`
- `String soundEventIdLocal`  
  _protected_
- `String soundEventIdWorld`  
  _protected_
- `int soundEventIndexLocal`  
  _transient_
- `int soundEventIndexWorld`  
  _transient_

#### Methods / Constructors

- **method** `new ApplicationEffects()`
- **ctor** `build()`
- **ctor** `for(int i = 0; i < this.particles.length; i++)`
- **ctor** `for(int i = 0; i < this.firstPersonParticles.length; i++)`
- **ctor** `getAssetMap()`
- **method** `float getHorizontalSpeedMultiplier()`  
  _public_
- **ctor** `getIndex(this.soundEventIdLocal)`
- **ctor** `getIndex(this.soundEventIdWorld)`
- **method** `float getKnockbackMultiplier()`  
  _public_
- **ctor** `if(this.particles != null && this.particles.length > 0)`
- **ctor** `if(this.firstPersonParticles != null && this.firstPersonParticles.length > 0)`
- **ctor** `if(this.soundEventIdLocal != null)`
- **ctor** `if(this.soundEventIdWorld != null)`
- **method** `void processConfig()`  
  _protected_
- **method** `ApplicationEffects toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

