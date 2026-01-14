# server/spawning/blockstates/SpawnMarkerBlockStateSystems$AddOrRemove.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/blockstates/SpawnMarkerBlockStateSystems$AddOrRemove.java`

## Types

### class `AddOrRemove`

```java
public class AddOrRemove extends RefSystem<ChunkStore> /* */
```

#### Fields

- `SpawnMarkerBlockState> componentType`
- `Store<EntityStore> entityStore`
- `Ref<EntityStore> marker`
- `PersistentRef markerReference`
- `SpawnMarkerBlockState state`
- `World world`

#### Methods / Constructors

- **method** `public AddOrRemove(ComponentType<ChunkStore, SpawnMarkerBlockState> componentType)`
- **ctor** `getComponent(ref, this.componentType)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getSpawnMarkerReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(reason == RemoveReason.REMOVE)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(marker, RemoveReason.REMOVE)`

