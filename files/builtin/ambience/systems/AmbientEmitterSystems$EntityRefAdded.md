# builtin/ambience/systems/AmbientEmitterSystems$EntityRefAdded.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/ambience/systems/AmbientEmitterSystems$EntityRefAdded.java`

## Types

### class `EntityRefAdded`

```java
public class EntityRefAdded extends RefSystem<EntityStore> /* */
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

