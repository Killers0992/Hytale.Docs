# server/spawning/suppression/system/SpawnMarkerSuppressionSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/suppression/system/SpawnMarkerSuppressionSystem.java`

## Types

### class `SpawnMarkerSuppressionSystem`

```java
public class SpawnMarkerSuppressionSystem extends RefSystem<EntityStore>
```

#### Fields

- `SpawnMarkerEntity marker`
- `Query<EntityStore> query`  
  _final_
- `double radius`
- `double radiusSquared`
- `SpawnMarkerEntity> spawnMarkerEntityComponentType`
- `SpawnSuppressionController> spawnSuppressionControllerResourceType`
- `SpawnSuppressorEntry> spawnSuppressorMap`
- `SpawnSuppression suppression`
- `SpawnSuppressionController suppressionController`
- `TransformComponent transform`
- `TransformComponent> transformComponentType`
- `UUIDComponent uuid`
- `UUIDComponent> uuidComponentType`

#### Methods / Constructors

- **ctor** `getComponent(reference, this.spawnMarkerEntityComponentType)`
- **ctor** `getComponent(reference, this.transformComponentType)`
- **ctor** `getComponent(reference, this.uuidComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRadius()`
- **ctor** `getResource(this.spawnSuppressionControllerResourceType)`
- **ctor** `getSpawnSuppressorMap()`
- **ctor** `if(suppression == null)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> reference, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> reference, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public SpawnMarkerSuppressionSystem(ComponentType<EntityStore, SpawnMarkerEntity> spawnMarkerEntityComponentType, ResourceType<EntityStore, SpawnSuppressionController> spawnSuppressionControllerResourceType)`
- **ctor** `suppress(id)`

