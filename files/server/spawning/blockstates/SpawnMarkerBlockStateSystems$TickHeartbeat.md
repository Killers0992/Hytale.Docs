# server/spawning/blockstates/SpawnMarkerBlockStateSystems$TickHeartbeat.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/blockstates/SpawnMarkerBlockStateSystems$TickHeartbeat.java`

## Types

### class `TickHeartbeat`

```java
public class TickHeartbeat extends EntityTickingSystem<ChunkStore> /* */
```

#### Fields

- `SpawnMarkerBlockState> componentType`
- `return false`
- `Ref<ChunkStore> ref`
- `Ref<ChunkStore> ref`
- `SpawnMarkerBlockState state`

#### Methods / Constructors

- **ctor** `getComponent(index, this.componentType)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `log("Creating new spawn marker due to desync with entity: %s", ref)`
- **ctor** `refreshMarkerLostTimeout()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `public TickHeartbeat(ComponentType<ChunkStore, SpawnMarkerBlockState> componentType)`

