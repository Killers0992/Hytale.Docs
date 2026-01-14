# server/core/modules/entity/damage/Damage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/Damage.java`

## Types

### class `Damage`

```java
public class Damage extends CancellableEcsEvent /* */ implements IMetaStore<Damage> /* */ implements IMetaStore<Damage> /* */
```

#### Fields

- `float amount`  
  _private_
- `MetaKey<Boolean> BLOCKED`  
  _final_
- `MetaKey<CameraEffect> CAMERA_EFFECT`  
  _final_
- `int cameraEffectIndex`  
  _final_
- `MetaKey<Boolean> CAN_BE_PREDICTED`  
  _final_
- `String causeId`
- `String COMMAND_NAME_UNKNOWN`  
  _final_
- `String commandName`  
  _final_
- `CommandSender commandSender`  
  _final_
- `DamageCause damageCauseAsset`
- `int damageCauseIndex`  
  _private_
- `Message damageCauseMessage`
- `Message damageCauseMessage`
- `MetaKey<String> DEATH_ICON`  
  _final_
- `Message displayName`
- `DisplayNameComponent displayNameComponent`
- `MetaKey<Float> HIT_ANGLE`  
  _final_
- `MetaKey<Vector4d> HIT_LOCATION`  
  _final_
- `MetaKey<Particles> IMPACT_PARTICLES`  
  _final_
- `MetaKey<SoundEffect> IMPACT_SOUND_EFFECT`  
  _final_
- `float initialAmount`  
  _final_
- `MetaKey<KnockbackComponent> KNOCKBACK_COMPONENT`  
  _final_
- `Message MESSAGE_GENERAL_DAMAGE_CAUSE_UNKNOWN`  
  _final_
- `MetaRegistry<Damage> META_REGISTRY`  
  _final_
- `IMetaStoreImpl<Damage> metaStore`  
  _final_
- `ModelParticle[] modelParticles`  
  _protected_
- `Source NULL_SOURCE`  
  _final_
- `MetaKey<SoundEffect> PLAYER_IMPACT_SOUND_EFFECT`  
  _final_
- `Ref<EntityStore> projectile`  
  _final_
- `int soundEventIndex`  
  _private_
- `Source source`  
  _private_
- `Ref<EntityStore> sourceRef`  
  _final_
- `MetaKey<Float> STAMINA_DRAIN_MULTIPLIER`  
  _final_
- `String type`  
  _final_
- `double viewDistance`  
  _protected_
- `WorldParticle[] worldParticles`  
  _protected_

#### Methods / Constructors

- **method** `public CameraEffect(int cameraEffectIndex)`
- **method** `int cameraEffectIndex()`  
  _public_
- **method** `public CommandSource(@Nonnull CommandSender commandSender, @Nonnull AbstractCommand cmd)`
- **method** `public CommandSource(@Nonnull CommandSender commandSender, @Nullable String commandName)`
- **method** `public Damage(@Nonnull Source source, @Nonnull DamageCause damageCause, float amount)`
- **method** `public Damage(@Nonnull Source source, int damageCauseIndex, float amount)`
- **method** `public EntitySource(@Nonnull Ref<EntityStore> sourceRef)`
- **method** `public EnvironmentSource(@Nonnull String type)`
- **method** `boolean equals(Object o)`  
  _final_
- **method** `float getAmount()`  
  _public_
- **ctor** `getAsset(this.damageCauseIndex)`
- **ctor** `getAsset(info.damageCauseIndex)`
- **method** `DamageCause getCause()`  
  _public_
- **method** `int getDamageCauseIndex()`  
  _public_
- **method** `Message getDeathMessage(@Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getDeathMessage(this, targetRef, componentAccessor)`
- **method** `Message getDeathMessage(@Nonnull Damage info, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _default_
- **method** `Message getDeathMessage(@Nonnull Damage info, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `Message getDeathMessage(@Nonnull Damage info, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `Message getDeathMessage(@Nonnull Damage info, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getDisplayName()`
- **method** `int getEffectIndex()`  
  _public_
- **method** `float getInitialAmount()`  
  _public_
- **method** `IMetaStoreImpl<Damage> getMetaStore()`  
  _public_
- **method** `ModelParticle[] getModelParticles()`  
  _public_
- **method** `Ref<EntityStore> getProjectile()`  
  _public_
- **method** `Ref<EntityStore> getRef()`  
  _public_
- **method** `int getSoundEventIndex()`  
  _public_
- **method** `Source getSource()`  
  _public_
- **method** `String getType()`  
  _public_
- **method** `double getViewDistance()`  
  _public_
- **method** `WorldParticle[] getWorldParticles()`  
  _public_
- **method** `int hashCode()`  
  _final_
- **ctor** `if(displayNameComponent != null)`
- **ctor** `if(displayName != null)`
- **method** `new MetaRegistry()`
- **ctor** `param("damageSource", damageCauseMessage)`
- **ctor** `param("damageSource", this.type)`
- **ctor** `param("damageSource", damageCauseMessage)`
- **method** `public Particles(@Nullable ModelParticle[] modelParticles, @Nullable WorldParticle[] worldParticles, double viewDistance)`
- **method** `public ProjectileSource(@Nonnull Ref<EntityStore> shooter, @Nonnull Ref<EntityStore> projectile)`
- **ctor** `registerMetaObject()`
- **ctor** `registerMetaObject()`
- **ctor** `registerMetaObject()`
- **ctor** `registerMetaObject()`
- **ctor** `registerMetaObject()`
- **ctor** `registerMetaObject()`
- **ctor** `registerMetaObject()`
- **ctor** `registerMetaObject(data -> Boolean.FALSE)`
- **ctor** `registerMetaObject()`
- **ctor** `registerMetaObject(data -> Boolean.FALSE)`
- **ctor** `registerMetaObject()`
- **method** `void setAmount(float amount)`  
  _public_
- **method** `void setDamageCauseIndex(int damageCauseIndex)`  
  _public_
- **method** `void setModelParticles(@Nullable ModelParticle[] modelParticles)`  
  _public_
- **method** `void setSoundEventIndex(int soundEventIndex)`  
  _public_
- **method** `void setSource(@Nonnull Source source)`  
  _public_
- **method** `void setViewDistance(double viewDistance)`  
  _public_
- **method** `void setWorldParticles(@Nullable WorldParticle[] worldParticles)`  
  _public_
- **method** `public SoundEffect(int soundEventIndex)`
- **ctor** `super(shooter)`
- **method** `String toString()`  
  _final_
- **ctor** `translation("server.general.damageCauses.unknown")`
- **ctor** `translation("server.general.damageCauses." + causeId)`

### class `Particles`

```java
static class Particles
```

#### Fields

- `ModelParticle[] modelParticles`  
  _protected_
- `double viewDistance`  
  _protected_
- `WorldParticle[] worldParticles`  
  _protected_

#### Methods / Constructors

- **method** `ModelParticle[] getModelParticles()`  
  _public_
- **method** `double getViewDistance()`  
  _public_
- **method** `WorldParticle[] getWorldParticles()`  
  _public_
- **method** `public Particles(@Nullable ModelParticle[] modelParticles, @Nullable WorldParticle[] worldParticles, double viewDistance)`
- **method** `void setModelParticles(@Nullable ModelParticle[] modelParticles)`  
  _public_
- **method** `void setViewDistance(double viewDistance)`  
  _public_
- **method** `void setWorldParticles(@Nullable WorldParticle[] worldParticles)`  
  _public_

### class `SoundEffect`

```java
static class SoundEffect
```

#### Fields

- `int soundEventIndex`  
  _private_

#### Methods / Constructors

- **method** `int getSoundEventIndex()`  
  _public_
- **method** `void setSoundEventIndex(int soundEventIndex)`  
  _public_
- **method** `public SoundEffect(int soundEventIndex)`

### class `CameraEffect`

```java
final class CameraEffect extends Record
```

#### Fields

- `int cameraEffectIndex`  
  _final_

#### Methods / Constructors

- **method** `public CameraEffect(int cameraEffectIndex)`
- **method** `int cameraEffectIndex()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int getEffectIndex()`  
  _public_
- **method** `int hashCode()`  
  _final_
- **method** `String toString()`  
  _final_

### interface `Source`

```java
static interface Source
```

#### Fields

- `String causeId`
- `DamageCause damageCauseAsset`
- `Message damageCauseMessage`

#### Methods / Constructors

- **ctor** `getAsset(info.damageCauseIndex)`
- **method** `Message getDeathMessage(@Nonnull Damage info, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _default_
- **ctor** `param("damageSource", damageCauseMessage)`
- **ctor** `translation("server.general.damageCauses." + causeId)`

### class `EnvironmentSource`

```java
static class EnvironmentSource implements Source /* */
```

#### Fields

- `String type`  
  _final_

#### Methods / Constructors

- **method** `public EnvironmentSource(@Nonnull String type)`
- **method** `Message getDeathMessage(@Nonnull Damage info, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `String getType()`  
  _public_
- **ctor** `param("damageSource", this.type)`

### class `EntitySource`

```java
static class EntitySource implements Source /* */
```

#### Fields

- `Message damageCauseMessage`
- `Message displayName`
- `DisplayNameComponent displayNameComponent`
- `Ref<EntityStore> sourceRef`  
  _final_

#### Methods / Constructors

- **method** `public EntitySource(@Nonnull Ref<EntityStore> sourceRef)`
- **method** `Message getDeathMessage(@Nonnull Damage info, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getDisplayName()`
- **method** `Ref<EntityStore> getRef()`  
  _public_
- **ctor** `if(displayNameComponent != null)`
- **ctor** `if(displayName != null)`
- **ctor** `param("damageSource", damageCauseMessage)`

### class `ProjectileSource`

```java
static class ProjectileSource extends EntitySource /* */
```

#### Fields

- `Ref<EntityStore> projectile`  
  _final_

#### Methods / Constructors

- **method** `Ref<EntityStore> getProjectile()`  
  _public_
- **method** `public ProjectileSource(@Nonnull Ref<EntityStore> shooter, @Nonnull Ref<EntityStore> projectile)`
- **ctor** `super(shooter)`

### class `CommandSource`

```java
static class CommandSource implements Source /* */
```

#### Fields

- `String COMMAND_NAME_UNKNOWN`  
  _final_
- `String commandName`  
  _final_
- `CommandSender commandSender`  
  _final_

#### Methods / Constructors

- **method** `public CommandSource(@Nonnull CommandSender commandSender, @Nonnull AbstractCommand cmd)`
- **method** `public CommandSource(@Nonnull CommandSender commandSender, @Nullable String commandName)`
- **method** `Message getDeathMessage(@Nonnull Damage info, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_

