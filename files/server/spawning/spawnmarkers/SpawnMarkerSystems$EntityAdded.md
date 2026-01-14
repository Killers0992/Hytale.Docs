# server/spawning/spawnmarkers/SpawnMarkerSystems$EntityAdded.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/spawnmarkers/SpawnMarkerSystems$EntityAdded.java`

## Types

### class `EntityAdded`

```java
public class EntityAdded extends RefSystem<EntityStore> /* */
```

#### Fields

- `SpawnMarkerEntity> componentType`
- `HytaleLogger.Api context`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `SpawnMarkerEntity entity`
- `Query<EntityStore> query`  
  _final_
- `UUIDComponent> uuidComponentType`

#### Methods / Constructors

- **ctor** `at(Level.FINE)`
- **method** `public EntityAdded(ComponentType<EntityStore, SpawnMarkerEntity> componentType)`
- **ctor** `getComponent(ref, this.componentType)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `refreshTimeout()`

