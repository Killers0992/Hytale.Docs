# server/core/modules/entity/system/UpdateLocationSystems$SpawnSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/UpdateLocationSystems$SpawnSystem.java`

## Types

### class `SpawnSystem`

```java
public class SpawnSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `Ref<ChunkStore> chunkRef`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `getChunkRef()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

