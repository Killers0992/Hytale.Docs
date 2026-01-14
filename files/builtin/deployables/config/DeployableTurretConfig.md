# builtin/deployables/config/DeployableTurretConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/deployables/config/DeployableTurretConfig.java`

## Types

### class `DeployableTurretConfig`

```java
public class DeployableTurretConfig extends DeployableConfig /* */
```

#### Fields

- `int ammo`  
  _protected_
- `double blockDistance`
- `Vector3i blockPosition`
- `BlockType blockType`
- `float burstCooldown`  
  _protected_
- `int burstCount`  
  _protected_
- `boolean canFire`
- `boolean canShootOwner`  
  _protected_
- `Ref<EntityStore> closestTarget`
- `Vector3d closestTargetPos`
- `BuilderCodec<DeployableTurretConfig> CODEC`  
  _final_
- `Damage damageEntry`
- `DeployableComponent deployableComponent`
- `float deployDelay`  
  _protected_
- `DespawnComponent despawn`
- `float detectionRadius`  
  _protected_
- `Vector3d direction`
- `Vector3d direction`
- `double distance`
- `boolean doLineOfSightTest`  
  _protected_
- `DeployableProjectileComponent dProjComponent`
- `double entityDistance`
- `Ref<EntityStore> entityRef`
- `return false`
- `Vector3d fwdDirection`
- `boolean hasTarget`
- `HeadRotation headRotationComponent`
- `AtomicReference<Boolean> hit`
- `int i`
- `Vector3d increment`
- `Vector3d increment`
- `int j`
- `KnockbackComponent knockbackComponent`
- `Vector3f lookRotation`
- `BlockMaterial material`
- `Instant now`
- `StandardPhysicsProvider physics`
- `Vector3d pos`
- `Vector3d pos`
- `boolean preferOwnerTarget`  
  _protected_
- `Vector3d prevPos`
- `ProjectileConfig projectileConfig`  
  _protected_
- `float projectileDamage`  
  _protected_
- `String projectileHitLocalSoundEventId`  
  _protected_
- `int projectileHitLocalSoundEventIndex`  
  _protected_
- `String projectileHitWorldSoundEventId`  
  _protected_
- `int projectileHitWorldSoundEventIndex`  
  _protected_
- `Knockback projectileKnockback`  
  _protected_
- `Vector3d projectilePosition`
- `float projectileRotationYaw`
- `List<Ref<EntityStore>> projectiles`
- `List<Ref<EntityStore>> projectilesForRemoval`
- `Vector3d> projectileSpawnOffsets`
- `Vector3d projectileSpawnPos`
- `TransformComponent projectileTransformComponent`
- `Vector3d projPos`
- `TransformComponent projTransformComponent`
- `Instant readyTime`
- `Vector3d relativeTargetOffset`
- `boolean respectTeams`  
  _protected_
- `Vector3d rootPos`
- `float rotationSpeed`  
  _protected_
- `Vector3d scanPos`
- `DeployableProjectileShooterComponent shooterComponent`
- `float shotInterval`  
  _protected_
- `int shotsFired`
- `Vector3f spawnOffset`
- `Vector3d spawnPos`
- `Ref<EntityStore> target`
- `List<Ref<EntityStore>> targetEntityRefs`
- `List<Ref<EntityStore>> targetEntityRefs`
- `Vector3f targetLookRotation`
- `Vector3d targetOffset`  
  _protected_
- `Vector3d targetPos`
- `Vector3d targetPosition`
- `TransformComponent targetTransformComponent`
- `TransformComponent targetTransformComponent`
- `TransformComponent targetTransformComponent`
- `Vector3d testFromPos`
- `WorldTimeResource timeManager`
- `float timeSinceLastAttack`
- `float trackableRadius`  
  _protected_
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `return true`
- `UUID uuid`
- `Vector3d vector3d1`
- `Vector3f whiteColor`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `add(rootPos)`
- **ctor** `add(projectileRef)`
- **ctor** `add(projectileRef)`
- **ctor** `add(projectileRef)`
- **ctor** `addSphere(world, pos, whiteColor, 0.10000000149011612D, 0.5F)`
- **ctor** `applyKnockback(ref, projectilePosition, projectileRotationYaw, store)`
- **method** `void applyKnockback(@Nonnull Ref<EntityStore> targetRef, @Nonnull Vector3d attackerPos, float attackerYaw, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `build()`
- **method** `Vector3d calculatedTargetPosition(@Nonnull Vector3d original)`  
  _private_
- **ctor** `clear()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `directionTo(pos, vector3d1)`
- **ctor** `directionTo(pos, targetPosition)`
- **ctor** `distanceSquaredTo(targetPos)`
- **ctor** `distanceSquaredTo(blockPosition.x + 0.5D, blockPosition.y + 0.5D, blockPosition.z + 0.5D)`
- **ctor** `distanceTo(targetPos)`
- **ctor** `executeDamage(ref, commandBuffer, damageEntry)`
- **ctor** `for(Ref<EntityStore> potentialTargetRef : targetEntityRefs)`
- **ctor** `for(int i = 0; i < 10; i++)`
- **ctor** `for(Ref<EntityStore> projectile : projectiles)`
- **ctor** `for(Ref<EntityStore> projectile : projectilesForRemoval)`
- **ctor** `for(int j = 0; j < 10; j++)`
- **ctor** `for(Ref<EntityStore> targetEntityRef : targetEntityRefs)`
- **ctor** `getActiveTarget()`
- **ctor** `getAsset(id)`
- **ctor** `getFlag(DeployableComponent.DeployableFlag.BURST_SHOTS)`
- **ctor** `getIndex(this.projectileHitWorldSoundEventId)`
- **ctor** `getIndex(this.projectileHitLocalSoundEventId)`
- **ctor** `getMaterial()`
- **ctor** `getNow()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPreviousTickPosition()`
- **ctor** `getProjectiles()`
- **ctor** `getProjectilesForRemoval()`
- **ctor** `getReferenceTo(index)`
- **ctor** `getSpawnOffset()`
- **ctor** `getTimeSinceLastAttack()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getYaw()`
- **ctor** `if(this.projectileHitWorldSoundEventId != null)`
- **ctor** `if(this.projectileHitLocalSoundEventId != null)`
- **ctor** `if(this.projectileSpawnOffsets != null)`
- **ctor** `if(shooterComponent == null)`
- **ctor** `if(!hasTarget)`
- **ctor** `if(closestTarget != null)`
- **ctor** `if(hasTarget)`
- **ctor** `if(shotsFired < this.burstCount && timeSinceLastAttack >= this.shotInterval)`
- **method** `else if(shotsFired >= this.burstCount && timeSinceLastAttack >= this.burstCooldown)`
- **ctor** `if(canFire && hasTarget)`
- **ctor** `if(this.projectileSpawnOffsets != null)`
- **ctor** `if(this.projectileKnockback != null)`
- **method** `boolean isValidTarget(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> targetRef)`  
  _private_
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `playAnimation(store, entityRef, this, "Deploy")`
- **ctor** `playAnimation(store, ref, this, "Deploy")`
- **ctor** `playAnimation(store, ref, this, "Loop")`
- **ctor** `playAnimation(store, ref, this, "Shoot")`
- **method** `void processConfig()`  
  _protected_
- **ctor** `projectileHit(targetEntityRef, projectileRef, shooterComponent, store, commandBuffer)`
- **method** `void projectileHit(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> projectileRef, @Nonnull DeployableProjectileShooterComponent shooterComponent, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _private_
- **ctor** `remove(projectile)`
- **ctor** `removeEntity(projectile, RemoveReason.REMOVE)`
- **ctor** `return(entityDistance < blockDistance)`
- **ctor** `scale(distance)`
- **ctor** `set(Boolean.TRUE)`
- **ctor** `setActiveTarget(closestTarget)`
- **ctor** `setFlag(DeployableComponent.DeployableFlag.STATE, 1)`
- **ctor** `setFlag(DeployableComponent.DeployableFlag.STATE, 2)`
- **ctor** `setFlag(DeployableComponent.DeployableFlag.STATE, 3)`
- **ctor** `setFlag(DeployableComponent.DeployableFlag.BURST_SHOTS, shotsFired + 1)`
- **ctor** `setFlag(DeployableComponent.DeployableFlag.BURST_SHOTS, 1)`
- **ctor** `setPreviousTickPosition(projPos)`
- **ctor** `setRotation(lookRotation)`
- **ctor** `setTimeSinceLastAttack(0.0F)`
- **method** `boolean testLineOfSight(@Nonnull Vector3d attackerPos, @Nonnull Vector3d targetPos, @Nonnull Vector3d direction, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _private_
- **method** `void tick(@Nonnull DeployableComponent deployableComponent, float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tickAttackState(entityRef, deployableComponent, dt, store, commandBuffer)`
- **method** `void tickAttackState(@Nonnull Ref<EntityStore> ref, @Nonnull DeployableComponent component, float dt, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _private_
- **ctor** `tickAwaitDeployState(entityRef, deployableComponent, store)`
- **method** `void tickAwaitDeployState(@Nonnull Ref<EntityStore> ref, @Nonnull DeployableComponent component, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `tickInitState(entityRef, deployableComponent, store, commandBuffer)`
- **method** `void tickInitState(@Nonnull Ref<EntityStore> entityRef, @Nonnull DeployableComponent component, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _private_
- **ctor** `tickStartDeployState(entityRef, deployableComponent, store)`
- **method** `void tickStartDeployState(@Nonnull Ref<EntityStore> ref, @Nonnull DeployableComponent component, @Nonnull Store<EntityStore> store)`  
  _private_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `updateProjectile(projectile, shooterComponent, store, commandBuffer)`
- **method** `void updateProjectile(@Nonnull Ref<EntityStore> projectileRef, @Nonnull DeployableProjectileShooterComponent shooterComponent, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _private_
- **ctor** `updateProjectiles(store, commandBuffer, shooterComponent)`
- **method** `void updateProjectiles(@Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull DeployableProjectileShooterComponent shooterComponent)`  
  _private_
- **method** `new Vector3d(0.0D, 0.0D, 0.0D)`
- **method** `new Vector3d(pos.x - targetPos.x, pos.y - targetPos.y, pos.z - targetPos.z)`
- **method** `new Vector3f(1.0F, 1.0F, 1.0F)`

