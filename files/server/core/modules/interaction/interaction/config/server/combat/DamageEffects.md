# server/core/modules/interaction/interaction/config/server/combat/DamageEffects.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/combat/DamageEffects.java`

## Types

### class `DamageEffects`

```java
public class DamageEffects implements NetworkSerializable<DamageEffects> /* */
```

#### Fields

- `String cameraEffectId`  
  _protected_
- `int cameraEffectIndex`  
  _protected_
- `BuilderCodec<DamageEffects> CODEC`  
  _final_
- `int i`
- `int i`
- `Knockback knockback`  
  _protected_
- `String localSoundEventId`  
  _protected_
- `int localSoundEventIndex`  
  _transient_
- `ModelParticle[] modelParticles`  
  _protected_
- `ModelParticle[] modelParticlesProtocol`
- `PlayerRef playerRef`
- `ObjectList<Ref<EntityStore>> playerRefs`
- `String playerSoundEventId`  
  _protected_
- `int playerSoundEventIndex`  
  _transient_
- `EntityStore> playerSpatialResource`
- `Vector3d position`
- `float staminaDrainMultiplier`  
  _protected_
- `TransformComponent transformComponent`
- `double viewDistance`  
  _protected_
- `WorldParticle[] worldParticles`  
  _protected_
- `WorldParticle[] worldParticlesProtocol`
- `String worldSoundEventId`  
  _protected_
- `int worldSoundEventIndex`  
  _transient_

#### Methods / Constructors

- **method** `void addToDamage(@Nonnull Damage damageEvent)`  
  _public_
- **ctor** `build()`
- **method** `public DamageEffects(ModelParticle[] modelParticles, WorldParticle[] worldParticles, String localSoundEventId, String worldSoundEventId, double viewDistance, Knockback knockback)`
- **method** `protected DamageEffects()`
- **ctor** `for(int i = 0; i < this.modelParticles.length; i++)`
- **ctor** `for(int i = 0; i < this.worldParticles.length; i++)`
- **method** `String getCameraEffectId()`  
  _public_
- **ctor** `getIndex(this.localSoundEventId)`
- **ctor** `getIndex(this.worldSoundEventId)`
- **ctor** `getIndex(this.playerSoundEventId)`
- **ctor** `getIndex(this.cameraEffectId)`
- **method** `Knockback getKnockback()`  
  _public_
- **method** `String getLocalSoundEventId()`  
  _public_
- **method** `int getLocalSoundEventIndex()`  
  _public_
- **method** `ModelParticle[] getModelParticles()`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getThreadLocalReferenceList()`
- **method** `double getViewDistance()`  
  _public_
- **method** `WorldParticle[] getWorldParticles()`  
  _public_
- **method** `String getWorldSoundEventId()`  
  _public_
- **method** `int getWorldSoundEventIndex()`  
  _public_
- **ctor** `if(this.localSoundEventId != null)`
- **ctor** `if(this.worldSoundEventId != null)`
- **ctor** `if(this.playerSoundEventId != null)`
- **ctor** `if(this.cameraEffectId != null)`
- **ctor** `if(this.worldSoundEventIndex != 0)`
- **ctor** `if(this.playerSoundEventIndex != 0)`
- **ctor** `if(this.worldParticles != null || this.modelParticles != null)`
- **ctor** `if(this.cameraEffectId != null)`
- **ctor** `if(this.staminaDrainMultiplier != 1.0F)`
- **ctor** `if(this.worldParticles != null)`
- **ctor** `if(this.worldSoundEventIndex != 0)`
- **ctor** `if(this.playerSoundEventIndex != 0)`
- **ctor** `if(playerRef != null)`
- **ctor** `playSoundEvent2dToPlayer(playerRef, this.playerSoundEventIndex, SoundCategory.SFX)`
- **ctor** `processConfig()`
- **method** `void processConfig()`  
  _protected_
- **method** `void spawnAtEntity(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Ref<EntityStore> ref)`  
  _public_
- **method** `DamageEffects toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

