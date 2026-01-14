# server/core/asset/type/fluid/FluidTicker$CachedAccessor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/fluid/FluidTicker$CachedAccessor.java`

## Types

### class `CachedAccessor`

```java
public class CachedAccessor extends AbstractCachedAccessor /* */ implements FluidTicker.Accessor /* */ implements FluidTicker.Accessor /* */
```

#### Fields

- `CachedAccessor accessor`
- `return accessor`
- `int BLOCK_COMPONENT`  
  _final_
- `Ref<ChunkStore> chunk`
- `CommandBuffer<ChunkStore> commandBuffer`  
  _private_
- `int FLUID_COMPONENT`  
  _final_
- `BlockSection selfBlockSection`  
  _public_
- `FluidSection selfFluidSection`  
  _public_
- `ThreadLocal<CachedAccessor> THREAD_LOCAL`  
  _final_
- `WorldChunk wc`

#### Methods / Constructors

- **method** `protected CachedAccessor()`
- **ctor** `get()`
- **method** `BlockSection getBlockSection(int cx, int cy, int cz)`  
  _public_
- **method** `FluidSection getFluidSection(int cx, int cy, int cz)`  
  _public_
- **ctor** `init(commandBuffer, section, blockSection, radius)`
- **method** `void init(CommandBuffer<ChunkStore> commandBuffer, @Nonnull FluidSection section, BlockSection blockSection, int radius)`  
  _private_
- **method** `CachedAccessor of(CommandBuffer<ChunkStore> commandBuffer, @Nonnull FluidSection section, BlockSection blockSection, int radius)`  
  _static_
- **method** `void setBlock(int x, int y, int z, int blockId)`  
  _public_
- **ctor** `setBlock(x, y, z, blockId)`
- **ctor** `super(2)`
- **ctor** `withInitial(CachedAccessor::new)`

