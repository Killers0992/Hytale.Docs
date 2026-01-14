# builtin/blockphysics/BlockPhysicsSystems$Ticking.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blockphysics/BlockPhysicsSystems$Ticking.java`

## Types

### class `Ticking`

```java
public class Ticking extends EntityTickingSystem<ChunkStore> /* */ implements DisableProcessingAssert /* */ implements DisableProcessingAssert /* */
```

#### Fields

- `BlockPhysicsSystems.CachedAccessor accessor`
- `BlockPhysics blockPhysics`
- `BlockSection blockSection`
- `BlockType blockType`
- `int blockX`
- `int blockY`
- `int blockZ`
- `Set<Dependency<ChunkStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `Store<EntityStore> entityStore`
- `int filler`
- `FluidSection fluidSection`
- `boolean isDeco`
- `BlockPhysics phys`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `int rotation`
- `ChunkSection section`
- `World world`
- `WorldChunk worldChunk`

#### Methods / Constructors

- **ctor** `catch(Exception t)`
- **ctor** `getAsset(blockId)`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getFiller(localX, localY, localZ)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getRotationIndex(localX, localY, localZ)`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `isDeco(localX, localY, localZ)`
- **ctor** `log("Failed to tick chunk: %s", section)`
- **method** `new MatchException(null, null)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_

