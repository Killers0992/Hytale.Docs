# server/core/modules/entity/player/PlayerChunkTrackerSystems$AddSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerChunkTrackerSystems$AddSystem.java`

## Types

### class `AddSystem`

```java
public class AddSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `ChunkTracker> CHUNK_TRACKER_COMPONENT_TYPE`
- `ChunkTracker chunkTrackerComponent`

#### Methods / Constructors

- **ctor** `getComponent(CHUNK_TRACKER_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `setReadyForChunks(true)`

