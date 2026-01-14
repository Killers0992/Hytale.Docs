# builtin/blocktick/system/ChunkBlockTickSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blocktick/system/ChunkBlockTickSystem.java`

## Types

### class `ChunkBlockTickSystem`

```java
public class ChunkBlockTickSystem
```

#### Fields

- `BlockType blockType`
- `int blockX`
- `int blockZ`
- `BlockChunk chunk`
- `BlockChunk> COMPONENT_TYPE`
- `WorldChunk> COMPONENT_TYPE`
- `Set<Dependency<ChunkStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `HytaleLogger LOGGER`  
  _final_
- `TickProcedure procedure`
- `Ref<ChunkStore> reference`
- `int ticked`
- `Instant time`
- `WorldChunk worldChunk`

#### Methods / Constructors

- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable t)`
- **ctor** `getAsset(blockId)`
- **ctor** `getComponent(index, COMPONENT_TYPE)`
- **ctor** `getComponent(index, COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getGameTime()`
- **ctor** `getLogger()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getTickProcedure(blockId)`
- **ctor** `getWorld()`
- **ctor** `if(ticked > 0)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `log("Failed to pre-tick chunk: %s", chunk)`
- **ctor** `log("Failed to tick chunk: %s", worldChunk)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `onTick(world, chunk, blockX, blockY, blockZ, blockId)`
- **ctor** `preTick(time)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `tick(reference, worldChunk)`
- **method** `void tick(Ref<ChunkStore> ref, @Nonnull WorldChunk worldChunk)`  
  _static_
- **method** `return tickProcedure(world, c, blockX, localY, blockZ, blockId)`
- **method** `BlockTickStrategy tickProcedure(@Nonnull World world, @Nonnull WorldChunk chunk, int blockX, int blockY, int blockZ, int blockId)`  
  _static_

### class `PreTick`

```java
static class PreTick extends EntityTickingSystem<ChunkStore>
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

### class `Ticking`

```java
static class Ticking extends EntityTickingSystem<ChunkStore>
```

#### Fields

- `BlockType blockType`
- `int blockX`
- `int blockZ`
- `WorldChunk> COMPONENT_TYPE`
- `Set<Dependency<ChunkStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `TickProcedure procedure`
- `Ref<ChunkStore> reference`
- `int ticked`
- `WorldChunk worldChunk`

#### Methods / Constructors

- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable t)`
- **ctor** `getAsset(blockId)`
- **ctor** `getComponent(index, COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getTickProcedure(blockId)`
- **ctor** `getWorld()`
- **ctor** `if(ticked > 0)`
- **ctor** `log("Failed to tick chunk: %s", worldChunk)`
- **ctor** `onTick(world, chunk, blockX, blockY, blockZ, blockId)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `tick(reference, worldChunk)`
- **method** `void tick(Ref<ChunkStore> ref, @Nonnull WorldChunk worldChunk)`  
  _static_
- **method** `return tickProcedure(world, c, blockX, localY, blockZ, blockId)`
- **method** `BlockTickStrategy tickProcedure(@Nonnull World world, @Nonnull WorldChunk chunk, int blockX, int blockY, int blockZ, int blockId)`  
  _static_

