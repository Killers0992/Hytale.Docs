# server/spawning/spawnmarkers/SpawnMarkerSystems$EntityAddedFromExternal.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/spawnmarkers/SpawnMarkerSystems$EntityAddedFromExternal.java`

## Types

### class `EntityAddedFromExternal`

```java
public class EntityAddedFromExternal extends RefSystem<EntityStore> /* */
```

#### Fields

- `SpawnMarkerEntity> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `SpawnMarkerEntity entity`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `public EntityAddedFromExternal(ComponentType<EntityStore, SpawnMarkerEntity> componentType)`
- **ctor** `getComponent(ref, this.componentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPreClearMarkersGroup()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `setGameTimeRespawn(null)`
- **ctor** `setRespawnCounter(0.0D)`
- **ctor** `setSpawnAfter(null)`
- **ctor** `setSpawnCount(0)`

