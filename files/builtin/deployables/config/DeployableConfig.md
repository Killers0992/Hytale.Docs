# builtin/deployables/config/DeployableConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/deployables/config/DeployableConfig.java`

## Types

### class `DeployableConfig`

```java
abstract class DeployableConfig implements NetworkSerializable<DeployableConfig>
```

#### Fields

- `boolean allowPlaceOnWalls`  
  _private_
- `String ambientSoundEventId`  
  _protected_
- `int ambientSoundEventIndex`  
  _transient_
- `BuilderCodec<DeployableConfig> BASE_CODEC`  
  _final_
- `CodecMapCodec<DeployableConfig> CODEC`  
  _final_
- `BuilderCodec<StatConfig> CODEC`  
  _final_
- `DeployableConfig config`
- `return config`
- `boolean countTowardsGlobalLimit`  
  _private_
- `boolean debugVisuals`  
  _private_
- `String deploySoundEventId`  
  _protected_
- `int deploySoundEventIndex`  
  _transient_
- `ModelParticle[] despawnParticles`  
  _protected_
- `String despawnSoundEventId`  
  _protected_
- `int despawnSoundEventIndex`  
  _transient_
- `String dieSoundEventId`  
  _protected_
- `int dieSoundEventIndex`  
  _transient_
- `EntityStore externalData`
- `EntityStore externalData`
- `Model generatedModel`  
  _protected_
- `Model generatedModelPreview`  
  _protected_
- `String hitboxCollisionConfigId`  
  _protected_
- `int hitboxCollisionConfigIndex`  
  _protected_
- `String id`  
  _private_
- `float initial`  
  _private_
- `boolean invulnerable`  
  _private_
- `float liveDuration`  
  _private_
- `float max`  
  _private_
- `int maxLiveCount`  
  _private_
- `String model`  
  _private_
- `String modelPreview`  
  _private_
- `float modelScale`  
  _private_
- `NetworkId networkIdComponent`
- `NetworkId networkIdComponent`
- `return null`
- `Ref<EntityStore> ref`
- `ModelParticle[] spawnParticles`  
  _protected_
- `StatConfig> statValues`
- `boolean wireframeDebugVisuals`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `new CodecMapCodec("Type")`
- **method** `new DeployableConfig()`
- **method** `void firstTick(@Nonnull DeployableComponent deployableComponent, float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `boolean getAllowPlaceOnWalls()`  
  _public_
- **method** `int getAmbientSoundEventIndex()`  
  _public_
- **method** `boolean getCountTowardsGlobalLimit()`  
  _public_
- **method** `boolean getDebugVisuals()`  
  _public_
- **method** `int getDeploySoundEventIndex()`  
  _public_
- **method** `ModelParticle[] getDespawnParticles()`  
  _public_
- **method** `int getDespawnSoundEventIndex()`  
  _public_
- **method** `int getDieSoundEventIndex()`  
  _public_
- **ctor** `getExternalData()`
- **ctor** `getExternalData()`
- **method** `int getHitboxCollisionConfigIndex()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(config.deploySoundEventId)`
- **ctor** `getIndex(config.despawnSoundEventId)`
- **ctor** `getIndex(config.dieSoundEventId)`
- **ctor** `getIndex(config.ambientSoundEventId)`
- **ctor** `getIndexOrDefault(config.hitboxCollisionConfigId, -1)`
- **method** `float getInitial()`  
  _public_
- **method** `boolean getInvulnerable()`  
  _public_
- **method** `float getLiveDuration()`  
  _public_
- **method** `long getLiveDurationInMillis()`  
  _public_
- **method** `float getMax()`  
  _public_
- **method** `int getMaxLiveCount()`  
  _public_
- **method** `Model getModel()`  
  _public_
- **method** `Model getModelPreview()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `ModelParticle[] getSpawnParticles()`  
  _public_
- **method** `StatConfig> getStatValues()`
- **method** `boolean getWireframeDebugVisuals()`  
  _public_
- **ctor** `if(config.deploySoundEventId != null)`
- **ctor** `if(config.despawnSoundEventId != null)`
- **ctor** `if(config.dieSoundEventId != null)`
- **ctor** `if(config.ambientSoundEventId != null)`
- **ctor** `if(config.generatedModel != null)`
- **ctor** `if(config.generatedModelPreview != null)`
- **ctor** `if(config.hitboxCollisionConfigId != null)`
- **ctor** `if(this.modelPreview != null)`
- **method** `void playAnimation(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull DeployableConfig config, @Nonnull String animationSetKey)`  
  _static_
- **method** `void processConfig(DeployableConfig config)`  
  _static_
- **method** `void stopAnimation(@Nonnull Store<EntityStore> store, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _static_
- **method** `void tick(@Nonnull DeployableComponent deployableComponent, float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `DeployableConfig toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

### class `StatConfig`

```java
static class StatConfig
```

#### Fields

- `BuilderCodec<StatConfig> CODEC`  
  _final_
- `float initial`  
  _private_
- `float max`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `float getInitial()`  
  _public_
- **method** `float getMax()`  
  _public_

