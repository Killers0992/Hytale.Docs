# server/spawning/suppression/system/ChunkSuppressionSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/suppression/system/ChunkSuppressionSystems.java`

## Types

### class `ChunkSuppressionSystems`

```java
public class ChunkSuppressionSystems
```

#### Fields

- `ChunkSuppressionEntry>> addQueue`
- `BlockChunk blockChunk`
- `ChunkSuppressionEntry> chunkSuppressionEntryComponentType`
- `ChunkSuppressionEntry> chunkSuppressionEntryComponentType`
- `ChunkSuppressionQueue> chunkSuppressionQueueResourceType`
- `BlockChunk> COMPONENT_TYPE`
- `ChunkSuppressionEntry entry`
- `ChunkSuppressionEntry> entry`
- `int i`
- `int i`
- `long index`
- `ChunkSuppressionQueue queue`
- `Ref<ChunkStore> ref`
- `Ref<ChunkStore> ref`
- `List<Ref<ChunkStore>> removeQueue`
- `SpawnSuppressionController spawnSuppressionController`
- `SpawnSuppressionController> spawnSuppressionControllerResourceType`
- `World world`

#### Methods / Constructors

- **method** `public ChunkAdded(ComponentType<ChunkStore, ChunkSuppressionEntry> chunkSuppressionEntryComponentType, ResourceType<EntityStore, SpawnSuppressionController> spawnSuppressionControllerResourceType)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `for(int i = 0; i < addQueue.size()`
- **ctor** `for(int i = 0; i < removeQueue.size()`
- **ctor** `get(index)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `getComponent(reference, COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getIndex()`
- **ctor** `getKey()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getResource(this.spawnSuppressionControllerResourceType)`
- **ctor** `getResource(this.chunkSuppressionQueueResourceType)`
- **ctor** `getToAdd()`
- **ctor** `getToRemove()`
- **ctor** `getWorld()`
- **ctor** `if(entry != null)`
- **ctor** `log("Annotated chunk index %s on load", index)`
- **ctor** `log("Annotated chunk %s from queue", ref)`
- **ctor** `log("Removed annotation from chunk %s from queue", ref)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> reference, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> reference, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `public Ticking(ComponentType<ChunkStore, ChunkSuppressionEntry> chunkSuppressionEntryComponentType, ResourceType<ChunkStore, ChunkSuppressionQueue> chunkSuppressionQueueResourceType)`
- **ctor** `tryRemoveComponent(ref, this.chunkSuppressionEntryComponentType)`

### class `ChunkAdded`

```java
static class ChunkAdded extends RefSystem<ChunkStore>
```

#### Fields

- `BlockChunk blockChunk`
- `ChunkSuppressionEntry> chunkSuppressionEntryComponentType`
- `BlockChunk> COMPONENT_TYPE`
- `ChunkSuppressionEntry entry`
- `long index`
- `SpawnSuppressionController spawnSuppressionController`
- `SpawnSuppressionController> spawnSuppressionControllerResourceType`
- `World world`

#### Methods / Constructors

- **method** `public ChunkAdded(ComponentType<ChunkStore, ChunkSuppressionEntry> chunkSuppressionEntryComponentType, ResourceType<EntityStore, SpawnSuppressionController> spawnSuppressionControllerResourceType)`
- **ctor** `get(index)`
- **ctor** `getComponent(reference, COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getIndex()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getResource(this.spawnSuppressionControllerResourceType)`
- **ctor** `getWorld()`
- **ctor** `if(entry != null)`
- **ctor** `log("Annotated chunk index %s on load", index)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> reference, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> reference, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_

### class `Ticking`

```java
static class Ticking extends TickingSystem<ChunkStore> /* */
```

#### Fields

- `ChunkSuppressionEntry>> addQueue`
- `ChunkSuppressionEntry> chunkSuppressionEntryComponentType`
- `ChunkSuppressionQueue> chunkSuppressionQueueResourceType`
- `ChunkSuppressionEntry> entry`
- `int i`
- `int i`
- `ChunkSuppressionQueue queue`
- `Ref<ChunkStore> ref`
- `Ref<ChunkStore> ref`
- `List<Ref<ChunkStore>> removeQueue`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `for(int i = 0; i < addQueue.size()`
- **ctor** `for(int i = 0; i < removeQueue.size()`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `getKey()`
- **ctor** `getResource(this.chunkSuppressionQueueResourceType)`
- **ctor** `getToAdd()`
- **ctor** `getToRemove()`
- **ctor** `log("Annotated chunk %s from queue", ref)`
- **ctor** `log("Removed annotation from chunk %s from queue", ref)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `public Ticking(ComponentType<ChunkStore, ChunkSuppressionEntry> chunkSuppressionEntryComponentType, ResourceType<ChunkStore, ChunkSuppressionQueue> chunkSuppressionQueueResourceType)`
- **ctor** `tryRemoveComponent(ref, this.chunkSuppressionEntryComponentType)`

