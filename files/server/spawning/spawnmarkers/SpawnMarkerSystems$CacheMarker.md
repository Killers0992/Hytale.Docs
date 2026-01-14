# server/spawning/spawnmarkers/SpawnMarkerSystems$CacheMarker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/spawnmarkers/SpawnMarkerSystems$CacheMarker.java`

## Types

### class `CacheMarker`

```java
public class CacheMarker extends RefSystem<EntityStore> /* */
```

#### Fields

- `SpawnMarkerEntity> componentType`
- `SpawnMarkerEntity entity`
- `SpawnMarker marker`

#### Methods / Constructors

- **method** `public CacheMarker(ComponentType<EntityStore, SpawnMarkerEntity> componentType)`
- **ctor** `getComponent(ref, this.componentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(marker == null)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `setCachedMarker(marker)`

