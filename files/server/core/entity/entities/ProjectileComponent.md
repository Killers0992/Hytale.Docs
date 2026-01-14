# server/core/entity/entities/ProjectileComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/ProjectileComponent.java`

## Types

### class `ProjectileComponent`

```java
public class ProjectileComponent implements Component<EntityStore> /* */
```

#### Fields

- `String appearance`  
  _transient_
- `String appearance`
- `WorldParticle bounceParticles`
- `float brokenDamageModifier`  
  _private_
- `Store<ChunkStore> chunkStore`
- `BuilderCodec<ProjectileComponent> CODEC`  
  _final_
- `Ref<EntityStore> creatorRef`
- `UUID creatorUuid`  
  _private_
- `Damage.ProjectileSource damageSource`
- `double deadTimer`  
  _private_
- `WorldParticle deathParticles`
- `double DEFAULT_DESPAWN_SECONDS`  
  _final_
- `Vector3d direction`
- `EntityStore entityStore`
- `ExplosionConfig explosionConfig`
- `return false`
- `return false`
- `boolean haveHit`  
  _private_
- `WorldParticle hitParticles`
- `Holder<EntityStore> holder`
- `return holder`
- `Vector3d lastBouncePosition`  
  _private_
- `WorldParticle missParticles`
- `EntityStore> playerSpatialResource`
- `EntityStore> playerSpatialResource`
- `EntityStore> playerSpatialResource`
- `EntityStore> playerSpatialResource`
- `Projectile projectile`  
  _transient_
- `String projectileAssetName`  
  _private_
- `ProjectileComponent projectileComponent`
- `ObjectList<Ref<EntityStore>> results`
- `ObjectList<Ref<EntityStore>> results`
- `ObjectList<Ref<EntityStore>> results`
- `ObjectList<Ref<EntityStore>> results`
- `Ref<EntityStore> shooterRef`
- `SimplePhysicsProvider simplePhysicsProvider`  
  _transient_
- `Entity targetEntity`
- `return true`
- `World world`

#### Methods / Constructors

- **method** `void applyBrokenPenalty(float penalty)`  
  _public_
- **method** `Holder<EntityStore> assembleDefaultProjectile(@Nonnull TimeResource time, @Nonnull String projectileAssetName, @Nonnull Vector3d position, @Nonnull Vector3f rotation)`  
  _static_
- **ctor** `assign(position)`
- **ctor** `assign(0.0D, 0.0D, 0.0D)`
- **ctor** `assign(0.0D, 0.0D, 0.0D)`
- **method** `void bounceHandler(@Nonnull Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `build()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `void computeStartOffset(boolean pitchAdjust, double verticalCenterShot, double horizontalCenterShot, double depthShot, float yaw, float pitch, @Nonnull Vector3d offset)`  
  _static_
- **method** `boolean consumeDeadTimer(float dt)`  
  _public_
- **ctor** `getAppearance()`
- **method** `String getAppearance()`  
  _public_
- **ctor** `getAsset(this.projectileAssetName)`
- **ctor** `getBounceParticles()`
- **method** `ProjectileComponent> getComponentType()`
- **ctor** `getDeadTime()`
- **ctor** `getDeadTimeMiss()`
- **ctor** `getDeathParticles()`
- **ctor** `getEntity(targetRef, componentAccessor)`
- **ctor** `getExplosionConfig()`
- **ctor** `getExternalData()`
- **ctor** `getHitParticles()`
- **ctor** `getMissParticles()`
- **method** `Projectile getProjectile()`  
  _public_
- **method** `String getProjectileAssetName()`  
  _public_
- **ctor** `getProjectileComponentType()`
- **ctor** `getRefFromUUID(this.creatorUuid)`
- **ctor** `getRefFromUUID(this.creatorUuid)`
- **method** `SimplePhysicsProvider getSimplePhysicsProvider()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getWorld()`
- **ctor** `if(this.projectile == null)`
- **ctor** `if(bounceParticles != null)`
- **ctor** `if(hitParticles != null)`
- **ctor** `if(targetEntity instanceof com.hypixel.hytale.server.core.entity.LivingEntity)`
- **ctor** `if(this.lastBouncePosition == null)`
- **ctor** `if(targetRef != null)`
- **ctor** `if(missParticles != null)`
- **ctor** `if(explosionConfig != null)`
- **ctor** `if(deathParticles != null)`
- **ctor** `if(depthShot != 0.0D)`
- **method** `new IllegalArgumentException("No projectile config typeName provided")`
- **method** `void impactHandler(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d position, @Nullable Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `boolean initialize()`  
  _public_
- **ctor** `initialize(this.projectile, boundingBox)`
- **method** `void initializePhysics(@Nonnull BoundingBox boundingBox)`  
  _public_
- **method** `boolean isOnGround()`  
  _public_
- **ctor** `isOnGround()`
- **ctor** `newHolder()`
- **method** `void onProjectileBounce(@Nonnull Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `onProjectileBounce(position, componentAccessor)`
- **method** `void onProjectileDeath(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d position, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onProjectileHitEvent(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d position, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _private_
- **ctor** `onProjectileHitEvent(ref, position, targetRef, componentAccessor)`
- **ctor** `onProjectileMissEvent(position, componentAccessor)`
- **method** `void onProjectileMissEvent(@Nonnull Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _private_
- **method** `public ProjectileComponent(@Nonnull String projectileAssetName)`
- **method** `new ProjectileComponent(projectileAssetName)`
- **method** `public ProjectileComponent(@Nonnull ProjectileComponent other)`
- **method** `new ProjectileComponent(this)`
- **method** `private ProjectileComponent()`
- **ctor** `return(this.deadTimer <= 0.0D)`
- **ctor** `setCreatorId(creatorUuid)`
- **ctor** `setLength(depthShot)`
- **ctor** `setProvideCharacterCollisions(true)`
- **ctor** `setVelocity(direction)`
- **method** `void shoot(@Nonnull Holder<EntityStore> holder, @Nonnull UUID creatorUuid, double x, double y, double z, float yaw, float pitch)`  
  _public_
- **method** `new SimplePhysicsProvider(this::bounceHandler, this::impactHandler)`
- **method** `new Vector3d(position)`
- **method** `new Vector3d()`
- **ctor** `vectorFromAngles(yaw, pitch, direction)`
- **ctor** `vectorFromAngles(yaw, pitchAdjust ? pitch : 0.0F, offset)`

