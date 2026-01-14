# server/core/modules/entity/damage/DamageCause.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/DamageCause.java`

## Types

### class `DamageCause`

```java
public class DamageCause implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, DamageCause>> /* */
```

#### Fields

- `String animationId`  
  _protected_
- `DamageCause>> ASSET_STORE`
- `return ASSET_STORE`
- `boolean bypassResistances`  
  _protected_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `DamageCause> CODEC`
- `DamageCause COMMAND`  
  _static_
- `String damageTextColor`  
  _protected_
- `AssetExtraInfo.Data data`  
  _protected_
- `String deathAnimationId`  
  _protected_
- `DamageCause DROWNING`  
  _static_
- `boolean durabilityLoss`  
  _protected_
- `DamageCause ENVIRONMENT`  
  _static_
- `DamageCause FALL`  
  _static_
- `String id`  
  _protected_
- `String inherits`  
  _protected_
- `DamageCause OUT_OF_WORLD`  
  _static_
- `DamageCause PHYSICAL`  
  _static_
- `DamageCause PROJECTILE`  
  _static_
- `boolean staminaLoss`  
  _protected_
- `DamageCause SUFFOCATION`  
  _static_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public DamageCause(@Nonnull String id)`
- **method** `public DamageCause(@Nonnull String id, @Nonnull String inherits, boolean durabilityLoss, boolean staminaLoss, boolean bypassResistances)`
- **ctor** `DamageCause(this.id, this.damageTextColor)`
- **method** `public DamageCause()`
- **method** `boolean doesBypassResistances()`  
  _public_
- **method** `String getAnimationId()`  
  _public_
- **method** `DamageCause> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `DamageCause>> getAssetStore()`
- **ctor** `getAssetStore(DamageCause.class)`
- **method** `String getDeathAnimationId()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `String getInherits()`  
  _public_
- **method** `boolean isDurabilityLoss()`  
  _public_
- **method** `boolean isStaminaLoss()`  
  _public_
- **method** `com.hypixel.hytale.protocol.DamageCause toPacket()`  
  _public_

