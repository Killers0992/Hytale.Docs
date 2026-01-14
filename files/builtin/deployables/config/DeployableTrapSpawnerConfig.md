# builtin/deployables/config/DeployableTrapSpawnerConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/deployables/config/DeployableTrapSpawnerConfig.java`

## Types

### class `DeployableTrapSpawnerConfig`

```java
public class DeployableTrapSpawnerConfig extends DeployableTrapConfig /* */
```

#### Fields

- `Vector3f childPosition`
- `BuilderCodec<DeployableTrapSpawnerConfig> CODEC`  
  _final_
- `DeployableConfig config`
- `String[] deployableSpawnerIds`  
  _private_
- `DeployableSpawner[] deployableSpawners`  
  _private_
- `Ref<EntityStore> entityRef`
- `int i`
- `String key`
- `int length`
- `< length`
- `Instant now`
- `Ref<EntityStore> parentOwner`
- `Vector3d parentPosition`
- `Vector3d position`
- `Vector3d[] positionOffsets`
- `float radius`
- `Instant readyTime`
- `World world`

#### Methods / Constructors

- **ctor** `afterDecode(config -> { if (config.deployableSpawnerIds != null)`
- **ctor** `build()`
- **ctor** `for(int i = 0; i < length; i++)`
- **ctor** `for(DeployableSpawner spawner : this.deployableSpawners)`
- **ctor** `for(Vector3d offset : positionOffsets)`
- **ctor** `getAsset(key)`
- **ctor** `getConfig()`
- **ctor** `getNow()`
- **ctor** `getOwner()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPositionOffsets()`
- **ctor** `getReferenceTo(index)`
- **ctor** `getWorld()`
- **ctor** `handleDetection(store, commandBuffer, entityRef, component, position, radius, DamageCause.PHYSICAL)`
- **ctor** `if(this.deployableSpawners != null)`
- **ctor** `if(spawner != null)`
- **ctor** `onTriggered(store, entityRef)`
- **method** `void onTriggered(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `playAnimation(store, entityRef, this, "Deploy")`
- **ctor** `playAnimation(store, entityRef, this, "Deploy")`
- **ctor** `setFlag(DeployableComponent.DeployableFlag.STATE, 1)`
- **ctor** `setFlag(DeployableComponent.DeployableFlag.STATE, 2)`
- **ctor** `setFlag(DeployableComponent.DeployableFlag.STATE, 3)`
- **ctor** `setFlag(DeployableComponent.DeployableFlag.STATE, 5)`
- **ctor** `setFlag(DeployableComponent.DeployableFlag.STATE, 6)`
- **ctor** `setFlag(DeployableComponent.DeployableFlag.STATE, 4)`
- **ctor** `setTimeSinceLastAttack(0.0F)`
- **method** `void tick(@Nonnull DeployableComponent deployableComponent, float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tickDeployAnimationState(store, deployableComponent, entityRef)`
- **method** `void tickDeployAnimationState(Store<EntityStore> store, DeployableComponent component, Ref<EntityStore> entityRef)`  
  _private_
- **ctor** `tickDeploymentState(store, deployableComponent, entityRef)`
- **method** `void tickDeploymentState(@Nonnull Store<EntityStore> store, @Nonnull DeployableComponent component, @Nonnull Ref<EntityStore> entityRef)`  
  _private_
- **ctor** `tickDespawnState(deployableComponent, entityRef, store)`
- **method** `void tickDespawnState(@Nonnull DeployableComponent component, @Nonnull Ref<EntityStore> entityRef, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `tickFuzeState(store, deployableComponent)`
- **method** `void tickFuzeState(@Nonnull Store<EntityStore> store, @Nonnull DeployableComponent component)`  
  _private_
- **ctor** `tickLiveState(store, deployableComponent, entityRef, commandBuffer, dt)`
- **method** `void tickLiveState(@Nonnull Store<EntityStore> store, @Nonnull DeployableComponent component, @Nonnull Ref<EntityStore> entityRef, CommandBuffer<EntityStore> commandBuffer, float dt)`  
  _private_
- **ctor** `tickTriggeredState(commandBuffer, store, deployableComponent, entityRef)`
- **method** `void tickTriggeredState(CommandBuffer<EntityStore> commandBuffer, @Nonnull Store<EntityStore> store, @Nonnull DeployableComponent component, @Nonnull Ref<EntityStore> entityRef)`  
  _private_
- **ctor** `toVector3f()`

