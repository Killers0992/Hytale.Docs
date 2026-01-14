# server/spawning/suppression/system/ChunkSuppressionSystems$Ticking.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/suppression/system/ChunkSuppressionSystems$Ticking.java`

## Types

### class `Ticking`

```java
public class Ticking extends TickingSystem<ChunkStore> /* */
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

