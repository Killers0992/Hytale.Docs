# server/spawning/blockstates/SpawnMarkerBlockStateSystems$SpawnMarkerTickHeartbeat.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/blockstates/SpawnMarkerBlockStateSystems$SpawnMarkerTickHeartbeat.java`

## Types

### class `SpawnMarkerTickHeartbeat`

```java
public class SpawnMarkerTickHeartbeat extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `WorldChunk chunk`
- `SpawnMarkerBlockReference> componentType`
- `return false`
- `SpawnMarkerBlockReference marker`
- `Vector3i pos`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `BlockState state`

#### Methods / Constructors

- **ctor** `getBlockPosition()`
- **ctor** `getComponent(index, this.componentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **ctor** `getState(pos.x, pos.y, pos.z)`
- **ctor** `if(chunk != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `log("Removing block spawn marker due to blockstate mismatch: %s", ref)`
- **ctor** `log("Removing block spawn marker due to origin chunk being unloaded: %s", ref)`
- **ctor** `refreshOriginLostTimeout()`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **method** `public SpawnMarkerTickHeartbeat(ComponentType<EntityStore, SpawnMarkerBlockReference> componentType)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

