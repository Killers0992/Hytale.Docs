# builtin/deployables/system/DeployablesSystem$DeployableRegisterer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/deployables/system/DeployablesSystem$DeployableRegisterer.java`

## Types

### class `DeployableRegisterer`

```java
public class DeployableRegisterer extends RefSystem<EntityStore> /* */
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

