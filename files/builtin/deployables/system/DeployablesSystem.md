# builtin/deployables/system/DeployablesSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/deployables/system/DeployablesSystem.java`

## Types

### class `DeployablesSystem`

```java
public class DeployablesSystem
```

#### Fields

- `DeployableComponent comp`
- `DeployableComponent deployableComponent`
- `DeployableComponent deployableComponent`
- `DeployableConfig deployableConfig`
- `DeployableConfig deployableConfig`
- `DeployableOwnerComponent deployableOwnerComponent`
- `DeployableOwnerComponent deployableOwnerComponent`
- `DeployableOwnerComponent deployableOwnerComponent`
- `int despawnSoundIndex`
- `int dieSoundIndex`
- `EntityStatValue healthStat`
- `Ref<EntityStore> ownerRef`
- `Ref<EntityStore> ownerRef`
- `Vector3d particlePosition`
- `Vector3f particlePositionOffset`
- `Vector3f particleRotation`
- `Direction particleRotationOffset`
- `ModelParticle[] particles`
- `ModelParticle[] particles`
- `EntityStore> playerSpatialResource`
- `Vector3d position`
- `Vector3d position`
- `int removeSound`
- `ObjectList<Ref<EntityStore>> results`
- `int soundIndex`
- `EntityStatMap statMap`

#### Methods / Constructors

- **ctor** `add(particlePositionOffset.x, particlePositionOffset.y, particlePositionOffset.z)`
- **method** `void deregisterOwner(@Nonnull Ref<EntityStore> ref, @Nonnull DeployableComponent deployableComponent, @Nonnull DeployableConfig deployableConfig)`  
  _static_
- **ctor** `deregisterOwner(ref, deployableComponent, deployableConfig)`
- **ctor** `for(ModelParticle particle : particles)`
- **ctor** `for(ModelParticle particle : particles)`
- **ctor** `getConfig()`
- **ctor** `getConfig()`
- **ctor** `getDeploySoundEventIndex()`
- **ctor** `getDespawnParticles()`
- **ctor** `getDespawnSoundEventIndex()`
- **ctor** `getDieSoundEventIndex()`
- **ctor** `getOwner()`
- **ctor** `getOwner()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPositionOffset()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRotationOffset()`
- **ctor** `getSpawnParticles()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `if(particlePositionOffset != null)`
- **ctor** `if(particleRotationOffset != null)`
- **ctor** `if(particles != null)`
- **ctor** `if(dieSoundIndex != 0)`
- **ctor** `if(statMap != null)`
- **ctor** `if(particles != null)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void spawnParticleEffect(Ref<EntityStore> sourceRef, CommandBuffer<EntityStore> commandBuffer, Vector3d position, ModelParticle particle)`  
  _static_
- **ctor** `spawnParticleEffect(ref, commandBuffer, position, particle)`
- **ctor** `spawnParticleEffect(ref, commandBuffer, position, particle)`
- **method** `void tick(float dt, int index, ArchetypeChunk<EntityStore> archetypeChunk, Store<EntityStore> store, CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tick(dt, index, archetypeChunk, store, commandBuffer)`
- **method** `void tick(float dt, int index, ArchetypeChunk<EntityStore> archetypeChunk, Store<EntityStore> store, CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tick(commandBuffer)`
- **method** `new Vector3d(position.x, position.y, position.z)`
- **method** `new Vector3f(0.0F, 0.0F, 0.0F)`
- **method** `new Vector3f(particleRotationOffset.yaw, particleRotationOffset.pitch, particleRotationOffset.roll)`

### class `DeployableTicker`

```java
static class DeployableTicker extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `DeployableComponent comp`

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void tick(float dt, int index, ArchetypeChunk<EntityStore> archetypeChunk, Store<EntityStore> store, CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tick(dt, index, archetypeChunk, store, commandBuffer)`

### class `DeployableRegisterer`

```java
static class DeployableRegisterer extends RefSystem<EntityStore> /* */
```

#### Fields

- `DeployableComponent deployableComponent`
- `DeployableComponent deployableComponent`
- `DeployableConfig deployableConfig`
- `DeployableConfig deployableConfig`
- `DeployableOwnerComponent deployableOwnerComponent`
- `DeployableOwnerComponent deployableOwnerComponent`
- `int despawnSoundIndex`
- `int dieSoundIndex`
- `EntityStatValue healthStat`
- `Ref<EntityStore> ownerRef`
- `Ref<EntityStore> ownerRef`
- `ModelParticle[] particles`
- `ModelParticle[] particles`
- `Vector3d position`
- `Vector3d position`
- `int removeSound`
- `int soundIndex`
- `EntityStatMap statMap`

#### Methods / Constructors

- **method** `void deregisterOwner(@Nonnull Ref<EntityStore> ref, @Nonnull DeployableComponent deployableComponent, @Nonnull DeployableConfig deployableConfig)`  
  _static_
- **ctor** `deregisterOwner(ref, deployableComponent, deployableConfig)`
- **ctor** `for(ModelParticle particle : particles)`
- **ctor** `for(ModelParticle particle : particles)`
- **ctor** `getConfig()`
- **ctor** `getConfig()`
- **ctor** `getDeploySoundEventIndex()`
- **ctor** `getDespawnParticles()`
- **ctor** `getDespawnSoundEventIndex()`
- **ctor** `getDieSoundEventIndex()`
- **ctor** `getOwner()`
- **ctor** `getOwner()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSpawnParticles()`
- **ctor** `if(particles != null)`
- **ctor** `if(dieSoundIndex != 0)`
- **ctor** `if(statMap != null)`
- **ctor** `if(particles != null)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `spawnParticleEffect(ref, commandBuffer, position, particle)`
- **ctor** `spawnParticleEffect(ref, commandBuffer, position, particle)`

### class `DeployableOwnerTicker`

```java
static class DeployableOwnerTicker extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `DeployableOwnerComponent deployableOwnerComponent`

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void tick(float dt, int index, ArchetypeChunk<EntityStore> archetypeChunk, Store<EntityStore> store, CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tick(commandBuffer)`

