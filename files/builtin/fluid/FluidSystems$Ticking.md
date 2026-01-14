# builtin/fluid/FluidSystems$Ticking.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/fluid/FluidSystems$Ticking.java`

## Types

### class `Ticking`

```java
public class Ticking extends EntityTickingSystem<ChunkStore> /* */
```

#### Fields

- `FluidTicker.CachedAccessor accessor`
- `BlockChunk blockChunkComponent`
- `BlockSection blockSection`
- `BlockSection blockSection1`
- `int blockX`
- `int blockY`
- `int blockZ`
- `Ref<ChunkStore> chunkRef`
- `ChunkSection chunkSectionComponent`
- `Set<Dependency<ChunkStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `Fluid fluid`
- `int fluidId`
- `FluidSection fluidSection1`
- `FluidSection fluidSectionComponent`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **ctor** `getAsset(fluidId)`
- **ctor** `getChunkColumnReference()`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getFluidId(x, y, z)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `if(fluidId == 0)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `of(commandBuffer, fluidSectionComponent, blockSection, 5)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `tick(commandBuffer1, accessor1, fluidSection1, blockSection1, fluid, fluidId, blockX, blockY, blockZ)`
- **ctor** `useParallel(archetypeChunkSize, taskCount)`

