# builtin/blocktick/system/ChunkBlockTickSystem$PreTick.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blocktick/system/ChunkBlockTickSystem$PreTick.java`

## Types

### class `PreTick`

```java
public class PreTick extends EntityTickingSystem<ChunkStore> /* */
```

#### Fields

- `BlockChunk chunk`
- `BlockChunk> COMPONENT_TYPE`
- `Instant time`

#### Methods / Constructors

- **ctor** `catch(Throwable t)`
- **ctor** `getComponent(index, COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getGameTime()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `log("Failed to pre-tick chunk: %s", chunk)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `preTick(time)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_

