# server/spawning/suppression/component/ChunkSuppressionQueue.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/suppression/component/ChunkSuppressionQueue.java`

## Types

### class `ChunkSuppressionQueue`

```java
public class ChunkSuppressionQueue implements Resource<ChunkStore> /* */
```

#### Fields

- `ChunkSuppressionQueue queue`
- `return queue`
- `ChunkSuppressionEntry>> toAdd`
- `List<Ref<ChunkStore>> toRemove`  
  _final_

#### Methods / Constructors

- **ctor** `add(reference)`
- **ctor** `addAll(this.toAdd)`
- **ctor** `addAll(this.toRemove)`
- **method** `new ChunkSuppressionQueue()`
- **method** `Resource<ChunkStore> clone()`  
  _public_
- **ctor** `getChunkSuppressionQueueResourceType()`
- **method** `ChunkSuppressionQueue> getResourceType()`
- **method** `ChunkSuppressionEntry>> getToAdd()`
- **method** `List<Ref<ChunkStore>> getToRemove()`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `void queueForAdd(@Nonnull Ref<ChunkStore> reference, @Nonnull ChunkSuppressionEntry entry)`  
  _public_
- **method** `void queueForRemove(Ref<ChunkStore> reference)`  
  _public_

