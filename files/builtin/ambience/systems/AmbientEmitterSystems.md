# builtin/ambience/systems/AmbientEmitterSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/ambience/systems/AmbientEmitterSystems.java`

## Types

### class `AmbientEmitterSystems`

```java
public class AmbientEmitterSystems
```

#### Fields

- `AudioComponent audioComponent`
- `AmbientEmitterComponent emitter`
- `AmbientEmitterComponent emitterComponent`
- `AmbientEmitterComponent emitterComponent`
- `Holder<EntityStore> emitterHolder`
- `Ref<EntityStore> emitterRef`
- `TransformComponent ownedEmitterTransform`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `TransformComponent transform`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `new AudioComponent()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSpawnedEmitter()`
- **ctor** `if(reason == RemoveReason.REMOVE)`
- **ctor** `if(emitterRef != null)`
- **ctor** `newHolder()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `removeEntity(emitterRef, RemoveReason.REMOVE)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `EntityAdded`

```java
static class EntityAdded extends HolderSystem<EntityStore>
```

#### Fields

- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `EntityRefAdded`

```java
static class EntityRefAdded extends RefSystem<EntityStore> /* */
```

#### Fields

- `AudioComponent audioComponent`
- `AmbientEmitterComponent emitterComponent`
- `AmbientEmitterComponent emitterComponent`
- `Holder<EntityStore> emitterHolder`
- `Ref<EntityStore> emitterRef`
- `Query<EntityStore> query`  
  _final_
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `new AudioComponent()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSpawnedEmitter()`
- **ctor** `if(reason == RemoveReason.REMOVE)`
- **ctor** `if(emitterRef != null)`
- **ctor** `newHolder()`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(emitterRef, RemoveReason.REMOVE)`

### class `Ticking`

```java
static class Ticking extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `AmbientEmitterComponent emitter`
- `TransformComponent ownedEmitterTransform`
- `Query<EntityStore> query`  
  _final_
- `TransformComponent transform`

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

