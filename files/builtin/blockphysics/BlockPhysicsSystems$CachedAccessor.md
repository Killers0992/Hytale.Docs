# builtin/blockphysics/BlockPhysicsSystems$CachedAccessor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blockphysics/BlockPhysicsSystems$CachedAccessor.java`

## Types

### class `CachedAccessor`

```java
public class CachedAccessor extends AbstractCachedAccessor /* */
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

