# server/core/asset/type/projectile/config/Projectile.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/projectile/config/Projectile.java`

## Types

### class `Projectile`

```java
public class Projectile implements JsonAssetWithMap<String, DefaultAssetMap<String, Projectile>>, BallisticData /* */
```

#### Fields

- `String appearance`  
  _protected_
- `Projectile>> ASSET_STORE`
- `return ASSET_STORE`
- `WorldParticle bounceParticles`  
  _protected_
- `String bounceSoundEventId`  
  _protected_
- `int bounceSoundEventIndex`  
  _transient_
- `double bounciness`  
  _protected_
- `Projectile> CODEC`
- `boolean computePitch`  
  _protected_
- `boolean computeRoll`  
  _protected_
- `boolean computeYaw`  
  _protected_
- `int damage`  
  _protected_
- `double dampingRotation`
- `AssetExtraInfo.Data data`  
  _protected_
- `double deadTime`  
  _protected_
- `double deadTimeMiss`  
  _protected_
- `boolean deathEffectsOnHit`  
  _protected_
- `WorldParticle deathParticles`  
  _protected_
- `String deathSoundEventId`  
  _protected_
- `int deathSoundEventIndex`  
  _transient_
- `double density`
- `double depthShot`  
  _protected_
- `ExplosionConfig explosionConfig`  
  _protected_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `double gravity`  
  _protected_
- `double height`  
  _protected_
- `WorldParticle hitParticles`  
  _protected_
- `String hitSoundEventId`  
  _protected_
- `int hitSoundEventIndex`  
  _transient_
- `double horizontalCenterShot`  
  _protected_
- `String id`  
  _protected_
- `double impactSlowdown`  
  _protected_
- `WorldParticle missParticles`  
  _protected_
- `String missSoundEventId`  
  _protected_
- `int missSoundEventIndex`  
  _transient_
- `double muzzleVelocity`  
  _protected_
- `boolean pitchAdjustShot`  
  _protected_
- `double radius`  
  _protected_
- `int result`
- `return result`
- `SimplePhysicsProvider.ROTATION_MODE rotationMode`  
  _protected_
- `double rotationSpeedVelocityRatio`
- `boolean sticksVertically`  
  _protected_
- `double swimmingDampingFactor`
- `long temp`
- `double terminalVelocity`  
  _protected_
- `Projectile that`
- `double timeToLive`  
  _protected_
- `return true`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `double verticalCenterShot`  
  _protected_
- `double waterHitImpulseLoss`
- `double waterTerminalVelocityMultiplier`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `doubleToLongBits(this.radius)`
- **ctor** `doubleToLongBits(this.height)`
- **ctor** `doubleToLongBits(this.verticalCenterShot)`
- **ctor** `doubleToLongBits(this.horizontalCenterShot)`
- **ctor** `doubleToLongBits(this.depthShot)`
- **ctor** `doubleToLongBits(this.muzzleVelocity)`
- **ctor** `doubleToLongBits(this.terminalVelocity)`
- **ctor** `doubleToLongBits(this.gravity)`
- **ctor** `doubleToLongBits(this.bounciness)`
- **ctor** `doubleToLongBits(this.impactSlowdown)`
- **ctor** `doubleToLongBits(this.timeToLive)`
- **ctor** `doubleToLongBits(this.deadTime)`
- **ctor** `doubleToLongBits(this.deadTimeMiss)`
- **ctor** `doubleToLongBits(this.density)`
- **ctor** `doubleToLongBits(this.waterTerminalVelocityMultiplier)`
- **ctor** `doubleToLongBits(this.waterHitImpulseLoss)`
- **ctor** `doubleToLongBits(this.dampingRotation)`
- **ctor** `doubleToLongBits(this.rotationSpeedVelocityRatio)`
- **ctor** `doubleToLongBits(this.swimmingDampingFactor)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `String getAppearance()`  
  _public_
- **method** `Projectile> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `Projectile>> getAssetStore()`
- **ctor** `getAssetStore(Projectile.class)`
- **method** `WorldParticle getBounceParticles()`  
  _public_
- **method** `String getBounceSoundEventId()`  
  _public_
- **method** `int getBounceSoundEventIndex()`  
  _public_
- **method** `double getBounciness()`  
  _public_
- **method** `int getDamage()`  
  _public_
- **method** `double getDampingRotation()`  
  _public_
- **method** `double getDeadTime()`  
  _public_
- **method** `double getDeadTimeMiss()`  
  _public_
- **method** `WorldParticle getDeathParticles()`  
  _public_
- **method** `String getDeathSoundEventId()`  
  _public_
- **method** `int getDeathSoundEventIndex()`  
  _public_
- **method** `double getDensity()`  
  _public_
- **method** `double getDepthShot()`  
  _public_
- **method** `ExplosionConfig getExplosionConfig()`  
  _public_
- **method** `double getGravity()`  
  _public_
- **method** `double getHeight()`  
  _public_
- **method** `WorldParticle getHitParticles()`  
  _public_
- **method** `String getHitSoundEventId()`  
  _public_
- **method** `int getHitSoundEventIndex()`  
  _public_
- **method** `double getHorizontalCenterShot()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `double getImpactSlowdown()`  
  _public_
- **ctor** `getIndex(this.bounceSoundEventId)`
- **ctor** `getIndex(this.hitSoundEventId)`
- **ctor** `getIndex(this.missSoundEventId)`
- **ctor** `getIndex(this.deathSoundEventId)`
- **method** `WorldParticle getMissParticles()`  
  _public_
- **method** `String getMissSoundEventId()`  
  _public_
- **method** `int getMissSoundEventIndex()`  
  _public_
- **method** `double getMuzzleVelocity()`  
  _public_
- **method** `double getRadius()`  
  _public_
- **method** `SimplePhysicsProvider.ROTATION_MODE getRotationMode()`  
  _public_
- **method** `double getRotationSpeedVelocityRatio()`  
  _public_
- **method** `double getSwimmingDampingFactor()`  
  _public_
- **method** `double getTerminalVelocity()`  
  _public_
- **method** `double getTimeToLive()`  
  _public_
- **method** `double getVerticalCenterShot()`  
  _public_
- **method** `double getWaterHitImpulseLoss()`  
  _public_
- **method** `double getWaterTerminalVelocityMultiplier()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `if(this.bounceSoundEventId != null)`
- **ctor** `if(this.hitSoundEventId != null)`
- **ctor** `if(this.missSoundEventId != null)`
- **ctor** `if(this.deathSoundEventId != null)`
- **method** `boolean isComputePitch()`  
  _public_
- **method** `boolean isComputeRoll()`  
  _public_
- **method** `boolean isComputeYaw()`  
  _public_
- **method** `boolean isDeathEffectsOnHit()`  
  _public_
- **method** `boolean isPitchAdjustShot()`  
  _public_
- **method** `boolean isSticksVertically()`  
  _public_
- **method** `void processConfig()`  
  _protected_
- **method** `String toString()`  
  _public_

