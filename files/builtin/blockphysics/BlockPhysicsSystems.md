# builtin/blockphysics/BlockPhysicsSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blockphysics/BlockPhysicsSystems.java`

## Types

### class `BlockPhysicsSystems`

```java
public class BlockPhysicsSystems
```

#### Fields

- `BlockPhysicsSystems.CachedAccessor accessor`
- `CachedAccessor accessor`
- `return accessor`
- `int BLOCK_COMPONENT`  
  _final_
- `BlockSection blockChunk`
- `BlockSection blockChunk`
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
- `int FLUID_COMPONENT`  
  _final_
- `FluidSection fluidSection`
- `boolean isDeco`
- `int ix`
- `int ix`
- `int iy`
- `int iy`
- `int iz`
- `int iz`
- `HytaleLogger LOGGER`  
  _final_
- `int MAX_SUPPORT_RADIUS`  
  _final_
- `BlockPhysics phys`
- `BlockPhysics physics`
- `int PHYSICS_COMPONENT`  
  _final_
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `int rotation`
- `ChunkSection section`
- `BlockSection selfBlockSection`  
  _protected_
- `FluidSection selfFluidSection`  
  _protected_
- `BlockPhysics selfPhysics`  
  _protected_
- `int support`
- `ThreadLocal<CachedAccessor> THREAD_LOCAL`  
  _final_
- `World world`
- `WorldChunk worldChunk`
- `int wx`
- `int wx`
- `int wy`
- `int wy`
- `int wz`
- `int wz`

#### Methods / Constructors

- **method** `protected CachedAccessor()`
- **ctor** `catch(Exception t)`
- **ctor** `for(int ix = -1; ix < 2; ix++)`
- **ctor** `for(int iz = -1; iz < 2; iz++)`
- **ctor** `for(int iy = -1; iy < 2; iy++)`
- **ctor** `for(int ix = -1; ix < 2; ix++)`
- **ctor** `for(int iz = -1; iz < 2; iz++)`
- **ctor** `for(int iy = -1; iy < 2; iy++)`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `getAsset(blockId)`
- **method** `BlockPhysics getBlockPhysics(int cx, int cy, int cz)`  
  _public_
- **method** `BlockSection getBlockSection(int cx, int cy, int cz)`  
  _public_
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getFiller(localX, localY, localZ)`
- **method** `FluidSection getFluidSection(int cx, int cy, int cz)`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getRotationIndex(localX, localY, localZ)`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(support <= maxSupportDistance)`
- **ctor** `init(commandBuffer, cx, cy, cz, radius)`
- **ctor** `isDeco(localX, localY, localZ)`
- **ctor** `log("Failed to tick chunk: %s", section)`
- **method** `new MatchException(null, null)`
- **method** `CachedAccessor of(ComponentAccessor<ChunkStore> commandBuffer, BlockSection blockSection, BlockPhysics section, FluidSection fluidSection, int cx, int cy, int cz, int radius)`  
  _static_
- **method** `void performBlockUpdate(int x, int y, int z, int maxSupportDistance)`  
  _public_
- **method** `void performBlockUpdate(int x, int y, int z)`  
  _public_
- **ctor** `setTicking(wx, wy, wz, true)`
- **ctor** `setTicking(wx, wy, wz, true)`
- **ctor** `super(3)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `withInitial(CachedAccessor::new)`

### class `Ticking`

```java
static class Ticking extends EntityTickingSystem<ChunkStore> /* */ implements DisableProcessingAssert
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

### class `CachedAccessor`

```java
static class CachedAccessor extends AbstractCachedAccessor
```

#### Fields

- `CachedAccessor accessor`
- `return accessor`
- `int BLOCK_COMPONENT`  
  _final_
- `BlockSection blockChunk`
- `BlockSection blockChunk`
- `int FLUID_COMPONENT`  
  _final_
- `int ix`
- `int ix`
- `int iy`
- `int iy`
- `int iz`
- `int iz`
- `BlockPhysics physics`
- `int PHYSICS_COMPONENT`  
  _final_
- `BlockSection selfBlockSection`  
  _protected_
- `FluidSection selfFluidSection`  
  _protected_
- `BlockPhysics selfPhysics`  
  _protected_
- `int support`
- `ThreadLocal<CachedAccessor> THREAD_LOCAL`  
  _final_
- `int wx`
- `int wx`
- `int wy`
- `int wy`
- `int wz`
- `int wz`

#### Methods / Constructors

- **method** `protected CachedAccessor()`
- **ctor** `for(int ix = -1; ix < 2; ix++)`
- **ctor** `for(int iz = -1; iz < 2; iz++)`
- **ctor** `for(int iy = -1; iy < 2; iy++)`
- **ctor** `for(int ix = -1; ix < 2; ix++)`
- **ctor** `for(int iz = -1; iz < 2; iz++)`
- **ctor** `for(int iy = -1; iy < 2; iy++)`
- **ctor** `get()`
- **method** `BlockPhysics getBlockPhysics(int cx, int cy, int cz)`  
  _public_
- **method** `BlockSection getBlockSection(int cx, int cy, int cz)`  
  _public_
- **method** `FluidSection getFluidSection(int cx, int cy, int cz)`  
  _public_
- **ctor** `if(support <= maxSupportDistance)`
- **ctor** `init(commandBuffer, cx, cy, cz, radius)`
- **method** `CachedAccessor of(ComponentAccessor<ChunkStore> commandBuffer, BlockSection blockSection, BlockPhysics section, FluidSection fluidSection, int cx, int cy, int cz, int radius)`  
  _static_
- **method** `void performBlockUpdate(int x, int y, int z, int maxSupportDistance)`  
  _public_
- **method** `void performBlockUpdate(int x, int y, int z)`  
  _public_
- **ctor** `setTicking(wx, wy, wz, true)`
- **ctor** `setTicking(wx, wy, wz, true)`
- **ctor** `super(3)`
- **ctor** `withInitial(CachedAccessor::new)`

